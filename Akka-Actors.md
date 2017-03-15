### Problem: Pattern match in Receive method doesn't work

### Given:

    import com.test.package.Foo._ // Foo contains the case class Bar definition

    def initialState: Receive = {
      case "Initial Message" =>
        context.become(nextState(param1, param2))
    }

    def nextState: Receive = {
      case msg: Bar =>
        // do something
    }

* "Initial Message" is sent to the actor
* Actor becomes nextState
* Bar is sent to actor
* Problem: Bar will be an unhandled message.

* Note: If msg in next state is generic, Bar will be handled: case msg =>


### Solution

* Import the case class explicitly:


    import com.test.package.Foo.Bar