# Stem Chain
* Define Yggdrash Time

## Stem and other branch network
* *Stem chain*은 이그드라시의 모든네트워크 입니다.
* Stem Chain안에 있는 트랜잭션은 다른네트워크들의 주소를 담고 있습니다.
    * 주소의 체계는 hash

## Stem chain time tables
Type                | express            | binary                   | Time
--------------------|--------------------|--------------------------|--------------
1 Block             | 1 block            | 0b1                      | 10 sec
1 Block Box         | 8,192 blocks       | 0b10000000000000         | 22.75 hours
1 Akashic Record    | 16 Block Boxs      | 0b100000000000000000     | 15.17 days
Stem annual ring    | 24 Akashic Records | 0b1100000000000000000000 | 364.08 days



## What is blockchain network Address
블록체인의 주소는 그 블록체인의 탄생시점을 기준으로 하는 특별한 uuid 이며
구성요소는 다음과 같습니다.
```json
{
  "blockchain-address" : {
    "name": "Blockchain name",
    "issuer" : "0x--- issuer address",
    "issueDate" : "utc-0 date time integer", 
    "meta":{
      "description": "blockchain description",
      "stem_time":"yggdrash stem time - integer",
      "contract":{
        "name":"contract name",
        "version":"contract",
        "hash":"contract hash"
      },
      "category":"category string",
      "symbol":"option currency"
    },
    "signiture":"issuer signiture"
  }
}
```

