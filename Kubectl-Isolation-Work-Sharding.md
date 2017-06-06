Please help break bad dependencies for kubectl.

Background: see [odd-kubectl-deps] and [kubectl isolation proposal]

|                             library |    who    |     PR     |        notes            |
|:------------------------------------|-----------|:----------:|:------------------------|
| pkg/api/validation                  | monopole  |  [#46317]  | awaiting approval |
| pkg/version                  | pwittrock  |    | committed locally|



[kubectl isolation proposal]: https://github.com/kubernetes/community/pull/598
[odd-kubectl-deps]: https://docs.google.com/a/google.com/document/d/1ZtbE6xZwSbz2sqQVW-chST2atLSZBbpXWxwauPjMfUk/pub

[#46317]: https://github.com/kubernetes/kubernetes/pull/46317
