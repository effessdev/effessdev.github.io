# Wi-Fi Is NOT Higher-Level Than IP. 🤨

## The misconception

I assumed Wi-Fi sat on top of IP. You flip Wi-Fi on; you get an IP address; you're online. So Wi-Fi feels like "the internet switch," and IP feels like some detail living underneath it.

Nope. It's the other way around.

### The cause

Here's why that mix-up happens so often. Wi-Fi is the part you actually touch. You toggle it, pick the network, type the password. The IP address, meanwhile, is often buried three menus deep in settings, if it shows up at all. Most people go years without ever seeing theirs. Since Wi-Fi is loud and visible and IP is quiet and hidden, it's easy to assume Wi-Fi is the bigger concept and IP is just some minor detail living underneath it. The UI never tells you otherwise.

## The real layering

**Wi-Fi is Layer 2 (data link).** Its whole job is moving frames between radio-adjacent devices, like your phone and your router. Wi-Fi only knows MAC addresses. It has _no concept_ of IP addresses, routing, or "the internet." A Wi-Fi chip is just as happy carrying non-IP traffic as IP traffic.

**IP is Layer 3 (network layer).** It knows about addresses, subnets, and routing across networks. IP doesn't care whether it's riding on Wi-Fi, Ethernet, cellular, or satellite. It's transport-agnostic.

## What actually happens

What actually happens when your phone joins home Wi-Fi:

1. Phone and router do a Wi-Fi (Layer 2) handshake (authentication and association). Zero mention of IP.
2. Once that link is up, your phone sends a **DHCP** request _over_ that Wi-Fi link to get an IP address.
3. _Now_ your phone has an IP, and IP packets get wrapped inside Wi-Fi frames to travel over the air.

## A useful analogy

Wi-Fi is the delivery truck. IP is the shipping label. The truck doesn't read labels; it just drives. The station reads the shipping label, finds the next station, and sends it in another truck to that station. Stations repeat this until the box reaches the destination. 🙂
