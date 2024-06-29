***>>>>>>>>>>>>>>>>>>>>>>>>>>***
***UNDER CONSTRUCTION***
***>>>>>>>>>>>>>>>>>>>>>>>>>>***


Using the other components contained in a `BButtonBundle` follow the same rules and reasoning that we covered for the `BPressState` component. They also have the same interfaces, so you can make minimal changes to switch between responding to the different button states.

Here is a quick list of all the state components in `BButtonBundle` for reference:
 - `BPressState`
 - `BHoverState`
 - `BMouseOverState`


## How It Works

### State Components

One of the intended ways you can respond to button interactions is by using the provided "state" components. 
These components each represent a state which only become active under certain conditions, 
and they also track whether the corresponding state just entered or exited activity.

> These components are updated based on the `bevy::prelude::Interaction` component included in the `bevy::prelude::ButtonBundle` to remain in parity with Bevy's own button design.

Here is a list of the state components provided, along with the conditions that trigger them:
 - `BPressState` - press (has parity with `Interaction::Pressed`)
 - `BHoverState` - mouse over, while not pressed (has parity with `Interaction::Hovered`)
 - `BMouseOverState` - mouse over, regardless of pressed

Uses `bevy::prelude::Interaction` to track the provided states.

## BButtonUpdateSet

Bevy does not provide a guarantee that systems will run in the same order every frame. Since the `just_entered` and `just_exited` are only true  thus an order needs to be established between the systems that use the button's state components and the ones that update them. The `BButtonPlugin` adds the systems that update these components to the `BButtonUpdateSet`, so you can easily specify whether your code should run before or afterwards. The order does not matter, as long as we can be sure that our systems run at least once every time the `BButtonUpdateSet` runs.

## Advanced Use Cases
### Using Without The Plugin
### Using Without The Bundle
