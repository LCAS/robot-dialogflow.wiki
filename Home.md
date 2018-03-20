# Welcome to the robot-dialogflow wiki!

## General setup
This is a simple simulation for [dialogflow](https://dialogflow.com/) with robots!

Steps:

1. Create a [dialogflow agent](https://dialogflow.com/docs/getting-started/building-your-first-agent)
1. Check your agent's `Client access token`
    ![](client-key.png)
1. Go to `https://lcas.lincoln.ac.uk/simrob/ACCESSTOKEN` where `ACCESSTOKEN` is replaced with you specific `Client access token` (e.g. https://lcas.lincoln.ac.uk/simrob/5c66d843be1f4675b80bfd65dcc9e6b4)
1. Configure your dialogflow fulfillment URL according, (e.g. `https://lcas.lincoln.ac.uk/simrob/5c66d843be1f4675b80bfd65dcc9e6b4/webhook`)
    ![](fulfilment.png)

## Map

This map shows the known locations in the museum. These are the places the robot can go to (see below).
![](map.png)

## Known Fulfilment Commands

The robot understands the following commands:

* `about(destination)` where `destination` is one of the known destinations in the museum
* `close_eyes()` closes the robot's eyes
* `open_eyes()` opens the robot's eyes
* `goto(destination)` drives the robot to the `destination` of the known destinations in the museum
* `website(url)` displays the `url` on the robot for visitors to see
* `wikipedia(query)` returns the introduction on the `query` from Wikipedia
* `whereami()` returns the current place of the robot
