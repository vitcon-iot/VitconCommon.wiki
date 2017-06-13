VitconCommon의 모든 class는 vitcon 네임스페이스에 속한다.

이는 VitconCommon뿐 아니라 Vitcon에서 제작한 대부분의 라이브러리에도 동일하다.

## VitconCRC32
> Class Name : CRC32

CRC계산 편의를 위해 작성된 라이브러리로 ZIP에서 사용하는 계산 식과 동일한 값을 제공한다.<br>

`CRC polynomial : 0xED88320`

### Public Member Functions
* Update : CRC 값을 계산
* Reset : 계산되어있는 CRC값을 초기화
* operator uint32_t : uint32_t로 형변환

## VitconSAA1064T
> Class Name : SAA1064T

SAA1064T 칩을 사용하는 4-digit FND 구동을 위한 라이브러리이다.

### Public Member Functions
* Number : 숫자를 표기
* Dot : 소수점을 표기
* Minus : '-'를 표기
* Byte : 바이너리 값 직접 입력
* Clear : 값 모두 지우기
* Send : 설정 값 전송

## VitconGP2Y0A21YK
> Class Name : GP2Y0A21YK

GP2Y0A21YK IR 거리센서의 구동을 위한 라이브러리이다.

### Public Memeber Functions
* GetDistance : 거리 읽기
