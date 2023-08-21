**For every important change or event related to Pyra, this page should include the date, what has changed/happened, the reason for it and the people involved. One can link issues, pull requests or releases if available.**

<br/>

## Changes/Events

### 2022-09-02 - Full Static Typing

Release [`v4.0.5`](https://github.com/tum-esm/pyra/releases/tag/v4.0.5) includes static types for the whole codebase. Additionally, we run strict [Mypy](https://github.com/python/mypy) checks on the whole code to detect any typing issues. The initial addition of static types is quite a bit of work for big codebases but there are many benefits when having it. So now, we have it.

Moritz decided that and Patrick agreed. Note added on 2023-08-21.

<br/>

### 2022-09-02 - Including the Upload in Pyra

Release [`v4.0.5`](https://github.com/tum-esm/pyra/releases/tag/v4.0.5) implements an upload client for the interferograms. We used to have some bash scripts in the style of the old Pyra (no version control or documentation) which used to work but then I (Moritz) could not find a way to change them or restart them. Since there were no tests for the scripts either, I (Moritz) decided to rewrite these upload scripts and include them in the Pyra codebase. The upload is fully statically typed and tested. The tests generate a bunch of sample directories, upload them to an actual remote server and check if the final state (uploaded correctly and removed locally) is as expected.

Moritz decided that and Patrick agreed. Note added on 2023-08-21.

<br/>