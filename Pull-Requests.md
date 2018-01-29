The following commands are available to you if you are the author of a pull request:
- `~wip`: Mark a pull request as "work in progress"
    - adds the `status: wip` label
    - removes the `status: needs review`, `status: needs testing`, and `status: ready to merge` labels
- `~qa`: Mark a pull request as "needs qa testing"
    - adds the `status: needs review` and `status: needs testing` labels
    - removes the `status: ready to merge`, and `status: wip` labels
___
The following commands are available to you if you are a collaborator:
- `~wip`: see above
- `~qa`: see above
- `~tested`: Mark a pull request as "tested"
    - removes the `status: needs testing`, and `status: wip` labels
- `~reviewed`: Mark a pull request as "reviewed"
    - removes the `status: needs review`, and `status: wip` labels
- `~ready`: Mark a pull request as "ready to merge"
    - adds the `status: ready to merge` label
    - removes the `status: needs review`, `status: needs testing`, and `status: wip` labels
