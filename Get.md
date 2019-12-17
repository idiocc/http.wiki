# <code><ins>get</ins>(</code><sub><br/>&nbsp;&nbsp;`path: string=,`<br/></sub><code>): <i>Tester</i></code>

Navigate to the path and store the result status code, body and headers in an internal state, used for assertions later using the `assert` method.

<table>
<tr><th colspan="2">get(path?)</th></tr>
<tr><td>

```js
async 'redirects to /'({ start }) {
  await start(middleware)
    .get()
    .assert(302)
    .assert('location', 'index.html')
},
async 'opens sitemap'({ start }) {
  await start(middleware)
    .get('/sitemap')
    .assert(200)
},
```
</td>
<td>

```
example/test/spec/get.js
  ✓  redirects to /
  ✓  opens sitemap

🦅  Executed 2 tests.
```
</td></tr>
</table>