## Andes Coachmark 
​
### Description 
​
AndesCoachmark is a component indent to guide the customers through the new features that are showing up on an app. This is designed for working "alone". It means that you just need to set up a few configurations.

​
Check the RFC [here](https://docs.google.com/document/d/1Bgkprwm9wNo4dc5Q2fC09t2Xak0qcWjHpSj62wjaSj4/edit) for more information about the definition. 
​
## Usage 
​
Showing a Coachmark needs the following three steps:

- Creating the steps
- Creating the model data
- Creating the component 
​
Here is an example of how you can build the `Coachmark`:

### Creating the steps

Every step highlights a single UIView and configures the title and the description of the tour. Also, the next button text has to be set, as well. The style will be describe it later.

```swift

let firstStep = AndesCoachMarkStepEntity(
   title: "Title", 
   description: "Description",
   view: firstView, 
   style: .rectangle,
   nextText: "Next"
)

let secondStep = AndesCoachMarkStepEntity(
   title: "Title", 
   description: "Despcription",
   view: firstView, 
   style: .circle,
   nextText: "Got it!"
)

```

### Creating the model data

The coachmark knows to handle the UIScrollView in order to scroll when is needed. It will do this for you if you set the scrollView in the model. Furthermore, you can set the completionHandler for performing actions when the coachmark finishes its tour.

```swift
let model = AndesCoachMarkEntity(
   steps: [firstStep, secondStep],
   scrollView: scrollView,
   completionHandler: nil
)
```

### Creating the coachmark

Finally, you create the component with a model:

```swift
let coachmark = AndesCoachMarkView(model: model)
```
​
## Highlighting Style 
​
The `style` duration is specified with an enum containing three different values:
​
- **rectangle** - The most common case
- **circle** - Use it only if the view to point is a circle


## Some considerations 
​
`start()` method must be used so that the coachmark show up on the screen.
​

If you need perform custom actions (tracking) you could use the callbacks delegate:

- **didClose**
- **didNext**

```swift
coachmark.delegate = self
```

## Let's see it in action
​
![andes-coachmark](https://user-images.githubusercontent.com/42151272/90563116-b314d200-e179-11ea-9d4c-ebad25c7add2.gif)

