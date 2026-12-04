# Changelog

## [0.10.10](https://github.com/luizfelmach/supabase-kubernetes/compare/v0.8.6...v0.10.10) (2026-12-04)


### ⚠ BREAKING CHANGES

* **api:** the deprecated database field is no longer supported.

### Features

* **api:** remove deprecated database field ([edb0aec](https://github.com/luizfelmach/supabase-kubernetes/commit/edb0aecc597c8ad85bc97d9bd56e9f8448f61ddf))
* **charts:** add configurable pod annotations ([c943746](https://github.com/luizfelmach/supabase-kubernetes/commit/c9437468bf9e9cd7ee74cac8c54546c7be460a97))
* **charts:** support extra objects and default hello function ([#298](https://github.com/luizfelmach/supabase-kubernetes/issues/298)) ([92d141c](https://github.com/luizfelmach/supabase-kubernetes/commit/92d141c88a00dfd27080477319bddd6ad19edba4))
* only feat without scope ([a8c1111](https://github.com/luizfelmach/supabase-kubernetes/commit/a8c11118c3e96fe5ddf73d13fd8331c221832690))


### Bug Fixes

* **charts:** correct default operator image tag ([8312d06](https://github.com/luizfelmach/supabase-kubernetes/commit/8312d067b4a4504e1c8ea9f10845eb838f025c39))
* **charts:** correct release marker comment spacing ([376bdfe](https://github.com/luizfelmach/supabase-kubernetes/commit/376bdfe2ecd970c7be746d513d91d8b1bdefa108))
* **ci:** test release automation ([b0cc399](https://github.com/luizfelmach/supabase-kubernetes/commit/b0cc399ecd334c85489416c8420d9f8ddbeb78fd))
* **operator:** handle missing database secret ([ddf362f](https://github.com/luizfelmach/supabase-kubernetes/commit/ddf362f760aef5fb54b7eff51c243db1cc314165))
* **vector:** collect component logs when the project uses an ExternalDatabase ([#295](https://github.com/luizfelmach/supabase-kubernetes/issues/295)) ([4a32681](https://github.com/luizfelmach/supabase-kubernetes/commit/4a326815c4a2189e501e60c073f129ecdcd59b7e))


### Miscellaneous Chores

* release 0.10.10 ([54ed75f](https://github.com/luizfelmach/supabase-kubernetes/commit/54ed75faf79c604308cd39f7e24df7ae1388aa41))
