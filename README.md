# Q3 NMOS Starter Kit

**Build a small NMOS system on one Windows PC.** This is a guide to using the individual applications together. [Download the five-app collection](https://github.com/Q3Media/Q3-NMOS-Starter-Kit/releases/tag/collection-2027-01-01) or download each application separately. The collection includes PTP Watcher and the four NMOS tools. Follow the manual setup below to connect them.

## What you can practise with the separate apps

- Build a local lab using the four separate NMOS applications and the PC’s loopback interface.
- Discover simulated senders and receivers through a registry and follow their first registrations.
- Practise preparing, cancelling and taking a video route without changing a physical device.
- Compare the controller’s crosspoint, the receiver’s IS-05 request and the registry’s declared connection for the same route.

## Your first NMOS route

Use the individual portable packages when available. Extract each into its own writable folder. Choose loopback throughout so the exercise stays on your PC. Manual addressing lets you get started without setting up DNS or Bonjour.

| Step | Application | What to do | Check before continuing |
| --- | --- | --- | --- |
| 1 | [Registry](https://github.com/Q3Media/Q3-NMOS-Registry) | Start in local learning mode | Copy the displayed URL, usually `http://127.0.0.1:3210` |
| 2 | [Dummy Sender](https://github.com/Q3Media/Q3-NMOS-Dummy-Sender) | Register manually at that URL | Look for its senders in Registry |
| 3 | [Virtual Receiver](https://github.com/Q3Media/Q3-NMOS-Virtual-Receiver) | Register at the same address | Find its receivers in Registry |
| 4 | [Controller](https://github.com/Q3Media/Q3-NMOS-Controller) | Connect manually using the same URL | Check the matrix shows both devices |

If port 3210 was unavailable, use the port shown by Registry in all three clients.

## Try a BCP-008 fault after routing

Enable **Tools → BCP-008 Status Simulation** in both simulated devices and restart them. Set Controller’s status display to **Always show**. Activate a video route, then select a fault on that input in Virtual Receiver. Double-click the warning in Controller to inspect the reported status. Reset the device to healthy and watch for the next status update.

## Predict what will happen

1. Unlock Controller in **Set + Take** mode and select one video crosspoint. Before pressing **Take**, check whether the virtual receiver has changed.
2. Press **Take** and lock the matrix again. Find the active settings and SDP in Virtual Receiver.
3. In Registry, inspect **Declared Connections**. Look for the sender UUID in the receiver record.
4. Look at the transaction history. Registry can show registration updates. The IS-05 control request went directly to the receiver, so look there for the command itself.

**Why is there no picture?** Dummy Sender describes a stream without sending media packets. You have exercised discovery and connection management. To investigate media delivery, the next step is a real RTP source and a suitable network interface.

When finished, stop the simulated endpoints before stopping the registry. Watch the resource list as each endpoint leaves.

[Explore the Q3 tools](https://github.com/Q3Media) · [Q3 Media Training](https://q3mediatraining.co.uk/)
