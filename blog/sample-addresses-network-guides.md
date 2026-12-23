---
title: "Sample Addresses for Network Guides: Creating Reproducible, Safe Examples"
date: "2026-12-23T12:00:37"
lastmod: "2026-12-23"
summary: "When using sample addresses, pick reserved ranges like 2001:db8::/32, TEST-NET, and example.com to ensure you don't accidentally hit live hosts or overlap with your reader's networks."
draft: false
---
## Why do sample addresses cause so many problems in network guides?
Configs and terminals will let you directly paste docs and can turn into live input on someone's network, ie a sample address. Whether you're an architect, an engineer, or a writer re-using someone else's snippet, you want to paste examples that look the same to every reader and are safe to actually run.

So everyone reading your docs can copy, paste, and run your sample without issues, it's gotta be safe at each step. Remember: no one's one paste away from a production outage, and no one should have to guess what your samples mean.

## Why do reserved and example namespaces matter?
For example ranges, reserved ranges prevent sample addresses from pointing to a real machine. They can't be assigned to anyone and per RFC 5737 shouldn't show up on the public Internet. Private RFC 1918 ranges are a little different, as they might conflict with a reader's LAN. Since every reader will see the same reserved range, nothing in the example hinges on their local environment.

Sample addresses are known to be harmless, and reserved ranges play a role in their harmlessness. There are three ways that reserved example ranges earn their keep:

- These can not be assigned to anyone, so examples never actually land on live hosts.
- These should be filtered by network operators to keep them away from live traffic.
- The same range is used everywhere by every reader, so the example is the same everywhere.

Private IP address ranges might be the trap. RFC 1918 blocks are intended for private networks and are already in use with numerous office and home LANs.

Try one in your example and the address might belong to a reader's router or printer. You can paste the command and you're really connecting to their hardware.

Oh hey, there's a documentation space for this very problem. Docs blocks aren't for local use at all, so there's no LAN interference.

[To quote from RFC 5737](https://www.rfc-editor.org/info/rfc5737) and not mince words:

> "Addresses within the TEST-NET-1, TEST-NET-2, and TEST-NET-3 blocks SHOULD NOT appear on the public Internet"


![Documentation Space Versus Private Networks](https://storage.googleapis.com/ft-uploaded-public-files/section_assets/t03631431run1798023144317_15ca6579e1232840/1798025988_b6b9a566_illustration.webp)

## Which reserved ranges should you use for IPv4, IPv6 and domain names?
Each network in your example should get its own TEST-NET block, while 2001:db8::/32 should be used for every IPv6 sample. Since 2001:db8::/32 is not assigned to anyone and can be filtered by network operators, it lends itself well to use in examples. Your examples or documentation should use example.com, a couple of other reserved example domains, plus the .example, .test and .invalid endings as described in RFC 6761. Decide on each range based on what your example is meant to show.

In IPv4, there are three TEST-NET blocks which provide the bulk of the working space. Each block is a /24 with 256 total addresses, which is plenty for a single guide.

| Block | Range | Use Case |
|---|---|---|
| TEST-NET-1 | 192.0.2.0/24 | The first host or network in the example |
| TEST-NET-2 | 198.51.100.0/24 | The second network for a multi-network example |
| TEST-NET-3 | 203.0.113.0/24 | For a third site or third network in your example |

Why three blocks as opposed to one? Well if you were just showing a single server, you'd only need to show one range. Once you're showing a router connecting two different sites, though, you want to show two networks that would look very different. Use TEST-NET-1 for the office, TEST-NET-2 for the data center, and TEST-NET-3 if a third site shows up. It's simple, but it works.

Do two networks ever share a block? Yes, and when they do, your diagram shows addresses on them as belonging to the same machine, which makes the topology no longer make sense.

Just like the address above, IPv6 uses a single prefix for all three blocks. Every sample address utilizes 2001:db8::/32. [According to the RFC Editor's record](https://www.rfc-editor.org/info/rfc3849/), this prefix should only be used for documentation purposes and that one shouldn't assign it to any end parties. As such, it shouldn't ever receive real traffic.

Within that prefix, create sample subnets such as 2001:db8:1::/48 for the first site and 2001:db8:2::/48 for the second. This follows the same logic as the IPv4 example, so your reader can follow both at once.

Since the prefix is not supposed to be used in a live environment, operators can safely filter it out. Even if a sample config gets copied onto a real router by accident, it won't do any harm.

The safest covers for domain names are example.com, a couple of other reserved example domains.

These three, along with .example (for documentation), .test (for testing DNS code), and .invalid (for invalid names) are [reserved by the IETF RFC Editor](https://www.rfc-editor.org/info/rfc2606).

In RFC 6761, these names receive special handling guidance. Meanwhile, our docs default to example.com. It's a clear placeholder for readers and unambiguous whether or not its a real site.

Choose the range necessary to make your point, not just the one you copied over in a previous step.

Think about this when you write:

- Select a range that aligns with what you want the reader to learn
- At the top of the guide, keep a short list of your chosen ranges
- Mark any .invalid name so the reader realizes it's meant to fail

Choosing a range is easy. Where trouble oftentimes start is when it slips across an entire guide.


![Choosing Reserved Namespaces for Examples](https://storage.googleapis.com/ft-uploaded-public-files/section_assets/t03631431run1798023144317_15ca6579e1232840/1798025990_a871ef73_illustration.webp)

## What are the most common mistakes when choosing sample addresses?
Most bad sample addresses come from five habits. They either point readers to a live system or don't let them fully copy your steps.

- Public IPs such as 8.8.8.8
- Private ranges such as 192.168.1.0/24
- Invented domains
- Mixed ranges across one guide
- Values copied from production

Everyone knows 8.8.8.8. So if you run that command - your traffic goes to someone else's server. You could have the same problem with your company's range. 

Private ranges feel safe, but 192.168.1.0/24 sits inside 192.168.0.0/16, a range reserved for private networks and not publicly routable. That's the trap. Your example collides with readers' own networks, and commands either fail or hit the wrong machine. Use a TEST-NET block.

Made up domain names can go either way. For instance, if you use a domain name like mycompany-test.com, someone else might have it next week. That's why there's an example.com domain reserved for use as examples.

Ranges are hard to comprehend. Say you have one step saying 192.0.2.5 and another saying 198.51.100.9, you definitely won't know which box is which. Try to pick one plan and stick to it.

If you're lifting hostnames and IPs directly from logs, it's risky as you could unintentionally reveal internal hostnames and customer details. Instead, swap every value for a placeholder from a reserved range.

If your readers could plug in your address and reach something real, it's the wrong address.

## How do you apply safe sample addresses in your documentation?
grep -RnE '\b[0-9]{1,3}(\.[0-9]{1,3}){3}\b' docs/ | grep -vE '192\.0\.2\.|198\.51\.100\.|203\.0\.113\.'


![A Reusable Plan for Safe Network Examples](https://storage.googleapis.com/ft-uploaded-public-files/section_assets/t03631431run1798023144317_15ca6579e1232840/1798025997_efa6f274_illustration.webp)

## How should teams keep sample addresses consistent over time?
Maintain a single address plan that the docs team owns like code, reusing it for everything from test fixtures to diagrams. Because operators will often filter ranges in documentation, if one accidentally gets into a live config, it will be failsafe.

Your real enemy is drift. It happens when a guide ships, someone copies a block into a new guide, and then slowly changes a few things. The fix is to keep your plan in one place and help build these habits by default:

- Put it as a versioned file the docs team owns and review diffs as you'd review code.
- Reuse the same plan in test fixtures, diagrams and templates so a router always looks the same in every guide.
- Check every new page against the plan before it merges.

Everyone gets the filtering part wrong. Like, who will realize that someone is leaking a 198.51.100.7 in their production config? In its RFC 5737, [the IETF reserves 192.0.2.0/24](https://www.rfc-editor.org/info/rfc5737), 198.51.100.0/24 and 203.0.113.0/24 for documentation purposes only. These IP blocks aren't meant for use locally which means operators can intentionally filter them out. This way, a sample that leaks out will be dropped instead of quietly going to a real host.

Here at [Example.com](https://example.com), our team keeps our own address plan in a single versioned file and reviews changes to it like code.

The example.com domain's reserved hostnames are reserved for use as examples in documentation. Treat your plan just like code and you'll keep your examples safe over time.

## What should you do first?
Choose the busiest guide you have, replace all real addresses with addresses from your plan, and run the commands to confirm they're still working. Focus on public IPs, private hosts and live customer domains. With one search, you'll find them. Then, perform the swap before your next release.
