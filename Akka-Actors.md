Problem: Pattern match in Receive method doesn't work

Given:

    import com.test.package.Foo._ // Foo contains the case class Bar definition

    def initialState: Receive = {
      case "Initial Message" =>
        context.become(nextState(param1, param2))
    }
