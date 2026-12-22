# MAC Changer lab | Network identity

**Kali Linux · macchanger · Wireshark · Six-day lab**

Can a network identify a trusted device solely by the MAC address it presents? In this lab I verified that an interface could present a different address and reviewed Ethernet traffic in Wireshark.

## Evidence and interpretation

| Work completed | What I learned |
| --- | --- |
| Identified the lab interface and reviewed its address in Kali Linux. | A baseline lets me distinguish the original interface state from a later change. |
| Verified a change to the interface’s reported MAC address. | The address presented by the operating system can change while the underlying hardware stays the same. |
| Captured traffic and examined Ethernet frames in Wireshark. | A frame records link-layer addresses. Those fields alone cannot establish who is using the device. |
| Reviewed MAC filtering and defensive controls. | An address allowlist provides limited assurance about device identity. |

## How I would investigate a change

A new address can reflect a device privacy feature, hardware replacement or unauthorized activity. I would compare the observation with authentication records and device inventory before escalating. Where stronger assurance is required, I would evaluate certificate-based network authentication.

## Interface verification

![Current and permanent vendor labels after the change and after restoration](screenshots/mac.png)

The top excerpt shows an unknown vendor for the temporary address. After restoration, both labels show VMware. The addresses are masked, so the vendor labels alone cannot prove an exact match.

## Scope and limitations

The lab demonstrated an interface address change. It did not establish that an enterprise network admitted an unauthorized device. The public summary excludes raw captures, hardware addresses, unredacted screenshots and operational commands.

[Portfolio](https://portfolio-xv5m.vercel.app/projects)
