# NDS - Nostr Domain System

A Nostr-based decentralized domain system—no CAs, no registrars, and no accounts—serving as an alternative to ENS, IPNS, HNS, PKDNS, etc.

## Domain Standard

```
 ____________________________Host___________________________________
|                                                                   |
npub180cvv07tjdrrgpa0j7j7tmnyl2yr6yr7l8j4s3evf6u64th6gkwsyjh6w6.nostr
|_____________________________________________________________| |___|
                     Bech32 Nostr Public Key                     TLD
```
NDS uses the Bech32 format for Nostr public keys, as specified in [NIP-19](https://github.com/nostr-protocol/nips/blob/master/19.md), due to the 63-character limit in [RFC 1034](https://datatracker.ietf.org/doc/html/rfc1034#page-7).

## Event

The event uses kind:32195.

The `d` tag is record key.

The `content` is record value.

## Example

```
{
  "kind": 32195,
  "id": "d7a92714f81d0f712e715556aee69ea6da6bfb287e6baf794a095d301d603ec7",
  "pubkey": "2729620da105979b22acfdfe9585274a78c282869b493abfa4120d3af2061298",
  "created_at": 1738869705,
  "tags": [
    ["d", "contentHash"],
  ],
  "content": "ipfs://bafybeiemxf5abjwjbikoz4mc3a3dla6ual3jsgpdr4cjr3oz3evfyavhwq/",
  "sig": "36d34e6448fe0223e9999361c39c492a208bc423d2fcdfc2a3404e04df7c22dc65bbbd62dbe8a4373c62e4d29aac285b5aa4bb9b4b8053bd6207a8b45fbd0c98"
}
```

## Records

Records are information stored under your domain, such as your avatar, header, websites, decentralized website and more. Anyone can read them.

### Core Records

|Type|`d` tag|`content` example|
|---|---|---|
|Avatar|avatar|ipfs://bafybeiaysi4s6lnjev27ln5icwm6tueaw2vdykrtjkwiphwekaywqhcjze/I/Bootsa.jpg.webp|
|Bio or description|description|The free encyclopedia|
|Website URL|url|ipfs://bafybeiaysi4s6lnjev27ln5icwm6tueaw2vdykrtjkwiphwekaywqhcjze/|
|Header/banner|header|ipfs://bafybeiaysi4s6lnjev27ln5icwm6tueaw2vdykrtjkwiphwekaywqhcjze/I/Bootsa.jpg.webp|
|Decentralized website|contentHash|ipfs://bafybeiaysi4s6lnjev27ln5icwm6tueaw2vdykrtjkwiphwekaywqhcjze/|

### Custom Records

It is possible to store any key-value pair records alongside standardized records.