# 땅콩 MCP (Ttangkong MCP)

한국 토지(필지) 정보를 AI 비서가 직접 찾아 답할 수 있게 해 주는 **원격 MCP 서버**입니다. 지번 주소로 지목·용도지역·도로 접면·공시지가, 땅콩 추정 시세, 주변 토지 실거래, 용도지역 규칙(건폐율·용적률·지을 수 있는 건축물)을 조회합니다.

설치할 것이 없습니다. 아래 주소 하나만 AI 앱에 등록하면 됩니다.

```
https://ttangkong.kr/mcp
```

- 방식: MCP Streamable HTTP (원격)
- 인증: 없음 · 무료
- 모든 도구는 **읽기 전용**입니다.
- 운영: 옥탑(Oktop) · 서비스 https://ttangkong.kr/

> 이 저장소에는 연결 안내만 있습니다. 서버 소스 코드는 공개하지 않습니다.

## English

A remote MCP server for Korean land parcels: land category, zoning, road frontage, officially assessed land price, the Ttangkong estimated land value, nearby land sales and zoning rules, looked up by lot-number (jibun) address. No installation, no sign-in, free and read-only.

---

## 연결 방법 / How to connect

### Gemini CLI
```bash
gemini extensions install https://github.com/auction-radar/ttangkong-mcp
```

### Claude (claude.ai · Claude Desktop)
설정 → 커넥터 → 사용자 지정 커넥터 추가 → URL `https://ttangkong.kr/mcp` (Settings → Connectors → Add custom connector).

### Claude Code
```bash
claude mcp add --transport http ttangkong https://ttangkong.kr/mcp
```

### 그 밖의 MCP 클라이언트 / Other MCP clients
```json
{
  "mcpServers": {
    "ttangkong": { "type": "http", "url": "https://ttangkong.kr/mcp" }
  }
}
```

---

## 도구 / Tools

| 도구 | 하는 일 |
|---|---|
| `find_parcel` | 필지 찾기(지번 주소 → 필지) |
| `get_parcel_facts` | 필지 기본 사실(지목·면적·용도지역·도로 접면·공시지가) |
| `get_land_value` | 토지 추정 시세 |
| `get_land_trades_nearby` | 주변 토지 실거래 |
| `get_zoning_rules` | 용도지역 규칙(건폐율·용적률·지을 수 있는 건축물) |

## 범위와 한계 / Scope and limits

추정 시세는 참고값이며 감정평가나 거래 가격이 아닙니다. 공시지가는 과세 기준이지 시세가 아닙니다. 용도지역 규칙은 그 지역의 일반 규칙이며 건축 허가를 뜻하지 않습니다. 자료가 없으면 없다고 답합니다.

The estimated value is a reference figure, not an appraisal or a sale price. The assessed land price is a tax base, not a market price. Zoning rules are general rules for the zone and do not mean a building permit will be granted.

## 문서 / Documents

- 안내 / Docs: https://auction-radar.com/legal/ttangkong_en.html
- 개인정보처리방침 / Privacy: https://auction-radar.com/legal/privacy_en.html
- 이용약관 / Terms: https://auction-radar.com/legal/terms_en.html
- 문의 / Support: auctioning@auction-radar.com
