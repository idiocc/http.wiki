# <code><ins>head</ins>(</code><sub><br/>&nbsp;&nbsp;`path: string=,`<br/></sub><code>): <i>Tester</i></code>

Send the `HEAD` request to the server.


<table>
<tr><th colspan="2">head(path?)</th></tr>
<tr><td>

```js
async 'sends redirect for index'({ start }) {
  await start(middleware)
    .head()
    .assert(302)
    .assert('location', 'index.html')
},
async 'sends 200 for sitemap'({ start }) {
  await start(middleware)
    .head('/sitemap')
    .assert(200)
},
```
</td>
<td>

```
example/test/spec/head.js
  ✓  sends redirect for index
  ✓  sends 200 for sitemap

🦅  Executed 2 tests.
```
</td></tr>
</table>