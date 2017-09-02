## 背景
pomelo rpc的callback会导致函数嵌套/回调地狱，尤其在含有分支时，由于函数嵌套导致无法共用后续的相同代码。因此，将rpc的callback转为Promise将极大提高代码的可读性/可维护性。

## 使用的特性
* node v8.0.0 新增的util.promisify函数。低于node v8.0.0，可使用第三方库bluebird。
* pomelo v0.8 新增的生命周期回调。

## 主要原理
在`game-server/app/servers/<server>`目录中新建lifecycle.js，示例内容如下：
```js
/* *******************************************
 * Copyright (c) 2016-2018
 * Heisenberg Co.,Ltd. All rights reserved.
 * Project      : treasures
 * File         : lifecycle.js
 * Created      : 2017-06-04
 * Author       : lee
 * *******************************************/
"use strict";

const util = require('util');

module.exports.beforeStartup = function(app, cb) {

    // do some operations before application start up
    cb();
};

module.exports.afterStartup = function(app, cb) {

    // do some operations after application start up
    cb();
};

module.exports.beforeShutdown = function(app, cb) {

    // do some operations before application shutdown down
    cb();
};

module.exports.afterStartAll = function(app) {

    // do some operations after all applications start up
    app.rpc.room.teamRemote.createTeam = util.promisify(app.rpc.room.teamRemote.createTeam);
    app.rpc.room.teamRemote.leaveTeam = util.promisify(app.rpc.room.teamRemote.leaveTeam);
    app.rpc.room.teamRemote.kickOutMember = util.promisify(app.rpc.room.teamRemote.kickOutMember);
    app.rpc.room.teamRemote.inviteJoinTeam = util.promisify(app.rpc.room.teamRemote.inviteJoinTeam);
    app.rpc.room.teamRemote.joinTeam = util.promisify(app.rpc.room.teamRemote.joinTeam);
};
```
可在lifecycle.js的afterStartAll函数中将rpc函数由callback方式重定义为Promise方式，则在handler和remote中，可以且只可以用Promise方式使用rpc函数。
例如，在handler使用时便可以这样：
```js
   /**
     * Create team.
     * Type: request.
     *
     * @param {{}} msg
     * @param {FrontendSession} session
     * @param {function} next
     */
    async createTeam(msg, session, next) {

        // Defense teamManager memory attack.
        /** @type {number} */
        const curTeamId = session.get('teamId');
        if (curTeamId) {
            session.set('teamId', undefined);
            session.push('teamId');
            await this.app.rpc.room.teamRemote.leaveTeam(session, session.uid, curTeamId);
        }

        const member = {name: session.get('playerName'), id: session.uid, sid: session.frontendId};
        /** @type {{code: number, teamId: number}} */
        const result = await this.app.rpc.room.teamRemote.createTeam(session, member);
        if (result.code === CODE.OK) {
            session.set('teamId', result.teamId);
            session.push('teamId');
            next(null, result);

            // Tell friends he is in team.
            const myself = await PlayerDao.getPlayer({id: session.uid});
            this.statusService.pushByUids(myself.friends, 'friendEnterTeam', {id: session.uid, teamId: result.teamId});
        } else {
            next(null, result);
        }
    }
```
在如上有if语句的情形下，也可以保持代码良好的可读性。