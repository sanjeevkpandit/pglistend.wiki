**Note:** Check the [configuration](https://github.com/sanjeevkpandit/pglistend/wiki/Configuration) first if you haven't already.

Add/edit these lines in your listener script (for e.g. `listener.js`):

```javascript
module.exports = function(h) {
    const {throttle, debounce, query, log, error} = h;

    return {
        'channel_1': (payload) => {
            // Do something
        },

        'channel_2': (payload) => {
            // Do something
        }
    };
};
```

Any channel can be defined using following syntax:
```javascript
'channel_name': (payload) => {
    // Do something
}
```

To implement throttle, use the following syntax:
```javascript
'channel_name': throttle(function, [wait=0], [options={}])
```
The above `throttle` uses Lodash's [throttle](https://lodash.com/docs#throttle) function.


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
