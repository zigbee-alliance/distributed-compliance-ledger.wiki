# Revocation of PAI By Proof of Key Possession Design

### User story
Member who can prove ownership of PAA private key can submit a transaction to publish the location of the CRL distribution point for that PAA. This information can be updated by the member using the same proof.

___

### API
- `GENERATE_NONCE`: request a nonce from DCL to challenge private key ownership (WIP: is nonce based challenge required?)
- `PUBLISH_CRL`: publish the location of the CRL distribution point

### Process (WIP)
![image](https://user-images.githubusercontent.com/125482303/230628577-7132d419-788d-4ba2-8ab0-817fa8a585c2.png)

Diagram source code:
```puml
@startuml Revocation by PoP
!pragma teoz true
hide footbox

skinparam SequenceMessageAlignment center

actor User as U
actor DCL as D
database Cache as C
database Ledger as L

U -> D: GENERATE_NONCE
D -> D: generate nonce
D -> C: store the nonce
D -> U: send the nonce
U -> U: sign the nonce with private key
U -> D: PUBLISH_CRL (includes signature)
D -> D: verify signature using public key
D -> L: REVOCE_X509_CERT
L -> L: the certificate and all child certificates are revoked
L -> D: OK
D -> C: remove the used nonce
D -> U: OK

@enduml
```

### Auth rules (TBD)
Member who can prove ownership of PAA private key can submit a transaction.

### Revocation message structure (WIP)

Currently proposed message structure is as follows:
```proto
message RevocationDistributionPoint {
 int32 vid;
 int32 pid (optional);
 string subjectKeyId (unique for PAIs);
 string dataUrl (RevocationDistributionPointURL);
 uint64 dataFileSize (optional);
 string dataChecksum (optional);
 int32 dataChecksumType (optional);
 int32 RevocationType = 1
}
```
where the `RevocationType` is the following enumeration:
- 0: UNDEFINED (should not be seen)
- 1: RFC5280 CRL

