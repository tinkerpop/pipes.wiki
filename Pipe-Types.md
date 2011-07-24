!https://github.com/tinkerpop/pipes/raw/master/doc/images/plumber-3.png!

There are 4 types of pipes.
  # @transform@: take an object of type @S@ and emit an object of type @E@.
  # @filter@: take an object of type @S@ and either emit it or not.
  # @sideEffect@: take an object of type @S@, perform some computation, emit the same object.
  # @branch@: take an object and select any number of paths to send it down.

The packaging of Pipes is set up such that there is a @transform@, @filter@, @sideeffect@, and @branch@ package. All pipes are instances of one of these 4 types.