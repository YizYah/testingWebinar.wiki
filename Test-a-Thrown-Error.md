![test-a-thrown-error](https://lh3.googleusercontent.com/pZsCtVm-V8Hopc_PBj8Fl-z52nVkJajW_5huN2prZsbgy9t0qAW_7gPfvMyXFlLzOOuaZXULSl4VE-i5ieSOvaupyPqgA5MQ1PTj3KkBLas_5WnEh5m6kMzOggqTJgO7c4KrTKO9u1-yqiqiCio-rHOuao12JAibl0coSqkjOWtdR0fdQsoSc0JDi4jyYEhjF-I3z5-rpT0nyyCuNMGZQEkYa5oN2RbEND0689A1toxOTG_cJPwl-p0FsgTHvOUVQEU8aX3pbNpu0HZ-leUYsLdYauF5UmGhRs5NoTVEUE3JPqMdJaHork5J3XKJpRfWQoIDyBi2zWLCgv0ihEq_1ZegQKW0vKW_y159hY87hsyE7DmM7Vb4utXsMpQQHt4IbdpkaYx9qvU6XJZWz6EaXZw5y2JbBUBU_xU_UlmO_2z3yS4eAXGiCOPM_ei0ZvXqiFSK8-vmR2c5ijbXyrkuyh_GT7JUKk3nD2HGP7NWFpfVRGev78-icTcMGpcj2pYy9ENdmOE3emZCDC--Tb48iUbAJfkDdNGjgezcAAjRb_DQdY3izqjRII8gzNwSlQcqAqJysipOhO_vBBZFN6EkAwefi1lCMkbB2wGgmurrdAGy0voL2Oq8XU4Yte_KwauPoi3Vp-v9OD5_LJNF_a3mxJsoNm9pAbpjpjOfaD5G8NdQMsSxhxPlumfFZ0SQ_ofah-qsI0FxtTd9ptzSHcedle4=w569-h224-no?authuser=0)

# Steps
1. Assign `error` as a variable
```
const error = t.throws(() => {
fn();
})
```

***

2. Make assertions on `error`
```
t.regex(error.message, /$regex$/);
```

# Notes
* Note the async version of (a):
```
const error = await t.throwsAsync(
async () => {
await fn();
})
```
* Snippet: `throws-assert`
