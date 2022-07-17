The first step is to create a Boolean class with a True and False instance. The Boolean class has a private constructor, so the only instance of this class that will ever exist are True and False. Note that this class has no properties. It doesn't need any, because all we need to be able to do is check if an instance of Boolean is equivalent to True or False

    class Boolean private constructor() {
        companion object {
            val True = Boolean()
            val False = Boolean()
        }
        ...
    }

The boolean operators can all be implemented using basic properties of if statements. The boolean operators cannot be overloaded (except not), so I have opted for named infix functions instead. We also add a toString() method to aid in debugging and outputting results

    infix fun or(other: Boolean) : Boolean {
        return if (this === True) True else other
    }

    infix fun and(other: Boolean) : Boolean {
        return if (this === True) other else False
    }

    infix fun xor(other: Boolean) : Boolean {
        return if (this === other) False else True
    }

    operator fun not() : Boolean {
        return if (this === True) False else True
    }

    override fun toString(): String {
        return if (this === True) "true" else "false"
    }