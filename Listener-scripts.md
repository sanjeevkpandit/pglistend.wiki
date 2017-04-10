**Note:** Check the [configuration](https://github.com/sanjeevkpandit/pglistend/wiki/Configuration) first if you haven't already.

Add/edit these lines in your listener script (for e.g. `listener.js`):

```javascript
module.exports = function(h) {
    const {throttle, log, query} = h;

    return {
        'vw_users_m': throttle((payload) => {
            log('update: queued a refresh task');

            // Execute the query
            query('REFRESH MATERIALIZED VIEW vw_users_materialized')
            .then(() => log('vw_users_materialized: finished refreshing the materialized view'));
        }, 3000),

        'vw_search_m': throttle((payload) => {
             log('upd: queued a refresh task');

            // Execute the query
             query('REFRESH MATERIALIZED VIEW vw_search_materialized')
             .then(() => log('vw_search_materialized: finished refreshing the materialized view'));
         }, 3000, {'leading': false, 'trailing': true}),

        'vw_persons_m': (payload) => {
            log('upd: queued a refresh task');

            // Execute the query
            query('REFRESH MATERIALIZED VIEW vw_persons_materialized')
            .then(() => log('vw_persons_materialized: finished refreshing the materialized view'));
        }
    };
};
```

In the above script, there are three channels: `vw_users_m`, `vw_search_m`, `vw_persons_m` to refresh three different views. Any channel can be defined using following syntax:
```javascript
'channel_name': (payload) => {
    ... //statements
}
```

To implement throttle, use the following syntax:
```javascript
'channel_name': throttle(function, [wait=0], [options={}])
```
The above `throttle` uses Lodash's [throttle](https://lodash.com/docs#throttle) function.

The `REFRESH` query is executed in following order.
* `vw_users_m`: The first request is executed and waits for 3 seconds to execute another request. Any other requests within that 3 seconds will not be executed. After 3 seconds, the next first request will be executed. In this case, `leading = true` and `trailing = false`.
* `vw_search_m`: It waits for 3 seconds after the first request and the last request within that time interval is executed. In this case, `leading = false` and `trailing = true`.
* `vw_persons_m`: For every `notify` request, the query is executed.

#### Helper functions

##### throttle

Creates a throttled function that only invokes func at most once per every wait milliseconds.

```javascript
throttle(func, [wait=0], [options={}])
```

##### debounce

Creates a debounced function that delays invoking func until after wait milliseconds have elapsed since the last time the debounced function was invoked.

```javascript
debounce(func, [wait=0], [options={}])
```

##### query

Executes a sql query on connected database(s).

```javascript
query(sql, params)
```

##### log

Logs message(s) in console.

```javascript
log(msg [, subst1, ..., substN])
```

##### error

Logs error message(s) in console.

```javascript
error(msg [, subst1, ..., substN])
```
