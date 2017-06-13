VitconCommon의 모든 class는 vitcon 네임스페이스에 속한다.<br>
이는 VitconCommon뿐 아니라 Vitcon에서 제작한 대부분의 라이브러리에도 동일하다.

# VitconCRC32
CRC계산 편의를 위해 작성된 라이브러리로 ZIP에서 사용하는 계산 식과 동일한 값을 제공한다.<br>
> CRC polynomial : 0xED88320

## Member Functions
### Public
* (constructor) : CRC32 class 생성자.
* Update : CRC 값을 계산.
* Reset : 계산되어있는 CRC값을 초기화.
* operator uint32_t : uint32_t로 형변환.

## Constants
### Member
* CRC32_BASE : CRC의 초기값.
### Static
* crc_table : CRC table.

