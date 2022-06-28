Sensor networks are complex, y'all.

Our scaling roadmap has *four* small products wrapped up into one. We can not journey our roadmap without completing all of these products.

## Wifi estimation sensors

The journey of wifi estimation begins with our sensors. Sensors need to be able to:

1. Report their operational status to a server on a regular basis (e.g. once every 5 minutes).
1. Listen for nearby devices in the 2.4GHz and 5GHz band.
1. Track how long a given device is nearby.
1. Communicate (anonymous) duration data at the end of the day.
1. Stay up-to-date with critical system updates.
1. Prevent all access from outside devices (the sensor is a "black hole")

We might consider a minute-by-minute live estimate of devices nearby, thus transforming our heartbeat from a simple "I'm here!" to a "I'm here, and I have friends!"

In the previous phase, we assumed all sensors were Raspberry Pis. In this scaling phase, we have introduced a second platform: Windows-based "circ desk" machines. While this does not change the operational requirements (they still need to track and communicate estimates of wifi usage), it does add complexity to both the sensor development and sensor deployment.

## Data collection server

Estimation data needs a home. Sensors using our server should be able to:

1. Use a unique API key to communicate security with the server.
1. Store data on a nightly basis regarding the duration that devices were nearby.
1. Notify that they are still operational (a "heartbeat")

Users of our server should be able to:

1. Check the operational status of a sensor or sensors at a given library.
1. Browse visualizations of the data.
1. Query and extract raw data for processing and analysis on their own.
1. Extract pre-processed data reflecting visualizations (e.g. summary statistics for users on a given day, in a given week, etc.)

## Deployment infrastructure

Sensor networks don't just grow on trees! We need infrastructure for deployment, and that applies to both the sensors and the server. For this phase, we assume that anyone doing deployments has access to and is comfortable using a Linux-based computer.

A State, region, or library IT director should be able to:

1. Prepare many (5-500) &mu;SD card images for Raspberry Pis using a single command.
1. Write images to &mu;SD cards using a single command.
1. Deploy server infrastructure.

Although not strictly deployment, infrastructure wants for care and feeding. Managers of a network should be able to:

1. Check fleet device health.
1. Enable/disable devices.
1. Backup/restore data.

## Documentation, support

It is assumed that this system might be deployed and used by one or more States, regional library systems, or individual libraries. In all cases, we will make assumptions about the knowledge and background about the users of these "sub-products." For example, for building and deploying the network, we must assume that the "user" is someone who has reasonable knowledge about building and deploying Linux systems and services. We do *not* make the same assumptions about who might use the data; there, we instead assume that a library director, librarian, or member of the public might be the consumer of our documentation and tools.

Ultimately, we expect this system to be *handed off*. We, as the builders of the system, will not be part of its life in perpetuity. Therefore, we document our work, to the best of our ability, as if a community of librarians and open source contributors will continue to build and support this work. 


