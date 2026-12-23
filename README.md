# NDS - Nostr Domain System

A Nostr-based decentralized domain system—no CAs, no registrars, and no accounts—serving as an alternative to ENS, IPNS, HNS, PKDNS, etc.

## Domain Standard

```
 ____________________________Host___________________________________
|                                                                   |
npub1ezxrxrulf983pxv0s2rg43hmnkq2f8u2jws335u8zhyqfd0x7llqu8c9he.nostr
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
  "created_at": 1797321024,
  "kind": 32195,
  "content": "ipfs://bafybeiaatfd5mzzvde5hz5cpyz64l66qdorui756kpwxsvafujuqsuiae4/",
  "tags": [
    [
      "d",
      "contenthash"
    ]
  ],
  "pubkey": "c88c330f9f494f10998f82868ac6fb9d80a49f8a93a118d38715c804b5e6f7fe",
  "id": "fc3a3657f57c7869b66decb9460a8da5aa6453a70500f242067be101ff0e278f",
  "sig": "43e70ddb8faf2c2dd265d25922b5876905d2a4697b7122f86022728a9bc574781d0c40bf50442b63a63eed0abd892d0c1ac5eb5c1dfab36ff081792b7ea0ebef"
}
```

## Records

Records are information stored under your domain, such as your avatar, header, websites, decentralized website and more. Anyone can read them.

### Core Records

|Type|`d` tag|`content` example|
|---|---|---|
|Avatar|avatar|ipfs://bafybeiaatfd5mzzvde5hz5cpyz64l66qdorui756kpwxsvafujuqsuiae4/nds.png|
|Bio or description|description|Hello world NDS - Nostr Domain System|
|Website URL|url|ipfs://bafybeiaatfd5mzzvde5hz5cpyz64l66qdorui756kpwxsvafujuqsuiae4/|
|Header/banner|header|ipfs://bafybeiaatfd5mzzvde5hz5cpyz64l66qdorui756kpwxsvafujuqsuiae4/nds.png|
|Decentralized website|contenthash|ipfs://bafybeiaatfd5mzzvde5hz5cpyz64l66qdorui756kpwxsvafujuqsuiae4/|

### Custom Records

It is possible to store any key-value pair records alongside standardized records.

## Awesome

[Dwebplorer - https://github.com/nuzulul/Dwebplorer](https://github.com/nuzulul/Dwebplorer)

[Awesome dWeb - https://nuzulul.github.io/awesome-dweb/#nds](https://nuzulul.github.io/awesome-dweb/#nds)

[Hello World NDS - ipns://npub1ezxrxrulf983pxv0s2rg43hmnkq2f8u2jws335u8zhyqfd0x7llqu8c9he.nostr/](ipns://npub1ezxrxrulf983pxv0s2rg43hmnkq2f8u2jws335u8zhyqfd0x7llqu8c9he.nostr/)