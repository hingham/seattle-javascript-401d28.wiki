## Suspense: Asynchronous Rendering

Objectives: 
* What happens with one page app? 
  * sometimes parts load at different times
  * pictures render can cause page to jump
  * Makes fast interactions feel instant
  * Slower interactions feel responsive
  * [Dan Abramov Talk](https://www.youtube.com/watch?v=6g3g0Q_XVb4)
  * API is not ready as of 2/14/2019
* `Fetcher` creates a `resource` that might be able to throw a promise as an error 
* Simulating timeout until it gets that data

## Hooks
* Officially new with React 16.8
* Special function that allow you to hook into react features
* We can reach in, grab something, hook into react features
* allow you to reuse stateful logic without changing your component hierarchy - similar to context
* [Abramov on hooks](https://www.youtube.com/watch?v=dpw9EHDh2bM&t=1449s)