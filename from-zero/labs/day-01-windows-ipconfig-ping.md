# Day 1 — Windows Networking Lab

## Objective
Learn how to inspect my computer's network settings and test communication with my router.

## Tools
- Windows Command Prompt
- ipconfig
- ping

## Exercise 1 — ipconfig

I opened Command Prompt and ran:

    ipconfig

I identified:
- IPv4 Address
- Default Gateway

### What I Learned
My IPv4 address identifies my device on the network.

My default gateway is usually my router's IP address, used to reach other networks.

## Exercise 2 — ping

I used ping to test connectivity to my default gateway.

My actual results:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%
- Average response time: 2ms

The successful test used my router's IPv6 link-local gateway address.

## What I Discovered

My computer successfully communicated with my router.

All four packets received responses.

A successful ping to my router does not prove that my internet connection is working.

## Engineering Conclusion

I used ipconfig to inspect my network configuration and ping to test connectivity to my default gateway.

The test showed 0% packet loss.

## Security

I have not published my actual network addresses.