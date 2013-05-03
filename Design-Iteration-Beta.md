#Specs
* all gfx need to be @2x for retina displays
* Person who starts the session is the "Creator"
* Person who enters the session is the "Participant"

#Walkthrough/Help
## Mockup
![Session Menu](https://f.cloud.github.com/assets/2692810/433540/1b8317d2-aed5-11e2-9e7f-264f1548220e.png)

### Intro
![Session Menu](https://f.cloud.github.com/assets/2692810/459791/99738322-b40a-11e2-92af-3f205208f0e2.png)
* Text will say ""

### Account
![Session Menu](https://f.cloud.github.com/assets/2692810/433540/1b8317d2-aed5-11e2-9e7f-264f1548220e.png)
* Header text: "Edit your Account"
* Body text: "You can edit your name, avatar and user color here.  You can also end the TowTruck session."
* User enters their name here in a field in the modal Walkthrough.
* In the middle of the modal is a screenshot of the Menu.

### Invite
![Session Menu](https://f.cloud.github.com/assets/2692810/433540/1b8317d2-aed5-11e2-9e7f-264f1548220e.png)
* Creator will see text that will say "Invite friends to the session."
* Participant will see text that will say "Add friends to the session."
* User invites a friend to the session in field in the modal Walkthrough.
* In the middle of the modal is a screenshot of the Invite window.

### Participants
![Session Menu](https://f.cloud.github.com/assets/2692810/433540/1b8317d2-aed5-11e2-9e7f-264f1548220e.png)
* Text will say ""
* In the middle of the modal is a screenshot of the Participant window.

### Chat
![Session Menu](https://f.cloud.github.com/assets/2692810/433540/1b8317d2-aed5-11e2-9e7f-264f1548220e.png)
* Text will say ""
* In the middle of the modal is a screenshot of the Chat window.

### WebRTC Audio
![Session Menu](https://f.cloud.github.com/assets/2692810/433540/1b8317d2-aed5-11e2-9e7f-264f1548220e.png)
* Text will say ""
* In the middle of the modal is a screenshot of the WebRTC window.

### Start
![Session Menu](https://f.cloud.github.com/assets/2692810/433540/1b8317d2-aed5-11e2-9e7f-264f1548220e.png)
* Text will say ""

## Interaction
* https://www.dropbox.com/s/k0x6g98uy42cmu8/walkthrough.mov

## Behaviors
* Disable user from clicking on dock and interacting, otherwise it will throw up windows during the Walkthrough.
* Any notifications, chats, etc should be behind the overlay, otherwise it will pop over the Walkthrough and confuse the user.
* Walkthrough needs pagination to tell user how many steps in Walkthrough there are.
* Walkthrough modal should stay in one place and not jump around.
* Walkthrough needs pagination to tell user how many steps in Walkthrough there are.
* Walkthrough has a skip button that ends the Walkthrough that says "I'm ready!"
* Arrow animates to point to the part of the dock.

#Dock
## Mockup
## Buttons
### Account
### Invite
### WebRTC
### Chat
### Participants
### Drag
## Behaviors
## Animations
## Windows
### Modals

#Account
## Mockup
### Menu
![Session Menu](https://f.cloud.github.com/assets/25260/457012/738f0556-b382-11e2-896a-00c841a7527b.png)
## Update name
## Update avatar
## Update color
## Feedback
## Help
## End Session

#Invite
## Mockup
## Window
### Creator
### Participant

#WebRTC Audio
## Mockup
## Windows
## Behaviors

#Chat
## Mockup
## Windows
## Behaviors

#Participants
## Mockup
## Windows
## Behaviors
### Creator POV
### Participant POV
## Interactions

#Participant-finger
## Mockup
## Names
## Cursors
## Behaviors
## Interactions

#Notifications
## Mockup
## Types
* you receive a chat msg
* participant joins your session
* participant leaves your session
* participant goes to a new page
* participant wants you to follow them to the new page
* you go to a new page (do we need this one? I think we should remove it. This one notifies you where the other user is, which doesnt scale to multiple users. I think moving forward, you will click a user's avatar to see where they are)
* Incoming audio chat
* Outgoing audio chat pending
* Audio chat failed
* Cannot connect to server
* Participant idle
* Ad hoc internal message (some developer or debug related things produce these)
* Maybe user has changed name or avatar?
* Leaving the session might happen because of timeout or explicit close; distinguishing these might be good
## Behaviors
## Interactions

#Participant joins ession
## Mockup
## Behaviors
## Interactions

#Participant leaves session
## Mockup
## Behaviors
## Interactions

#Creator ends session
## Mockup
## Behaviors
## Interactions