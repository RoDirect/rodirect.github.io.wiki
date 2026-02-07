## Query
`/{placeId}`

`/{placeId}/{gameInstanceId}`

`/{placeId}/{linkCode}`
#
`/{placeIdAndGameInstanceId_32Bit}` (32-bit)

`/{placeIdAndLinkCode_32Bit}` (32-bit)
```js
const encode32Bit=(placeId,code,b=Buffer.alloc(24))=>(
  b.writeBigUInt64LE(BigInt(placeId)),
  b.write(code.replace(/-/g,''),8,'hex'),
  b.toString('base64url')
); // NodeJS
```
```js
var encode32Bit=(placeId,code,b=new Uint8Array(24))=>(
  new DataView(b.buffer).setBigUint64(0,BigInt(placeId),!0),
  b.subarray(8).setFromHex(code.replace(/-/g,'')),
  b.toBase64({alphabet:"base64url",omitPadding:!0})
); // JS
```

## ?Parameters&
`placeId` Aliases `pid` `id` (Number)

`gameInstanceId` Aliases `giid` `gii` `gid` `sid` (36-char UUID FFFFFFFF-FFFF-FFFF-FFFF-FFFFFFFFFFFF)

`linkCode` (32-digit)

`accessCode` (36-char UUID FFFFFFFF-FFFF-FFFF-FFFF-FFFFFFFFFFFF)

`launchData` (URI encoded Component string)

`reservedServerAccessCode` `joinAttemptOrigin` `callId` `browserTrackerId` `referralPage` `referredByPlayerId`
***
## Examples
`rodirect.github.io/{placeId}`

`rodirect.github.io?placeId={placeid}`

Aliases `pid` `id`
#
`rodirect.github.io/{placeId}/{gameInstanceId}`

`rodirect.github.io/{placeId}?gameInstanceId={gameInstanceId}`

`rodirect.github.io?placeId={placeid}&gameInstanceId={gameInstanceId}`

Aliases `giid` `gii` `gid` `sid`
#
`rodirect.github.io/{placeId}/{linkCode}`

`rodirect.github.io/{placeId}?linkCode={linkCode}`

`rodirect.github.io?placeId={placeid}&linkCode={linkCode}`