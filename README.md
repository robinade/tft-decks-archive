# 롤체(TFT) 세트 19 덱·공략 한국어 아카이브

X 북마크 아카이브(x-bookmarks-archive)와 **완전히 분리된** 롤체 전용 아카이브입니다.

- 출처
  - [@comtftcom](https://x.com/comtftcom): 덱 카드(배치·추천 증강·레벨별 배치·잠금 해제 조건·추천 아이템 이미지), 작성자가 단 티어 투표, 팀 코드 답글, 패치 노트 요약
  - [@scilla_tftft](https://x.com/scilla_tftft): 해외 고수 해설 영상을 일본어로 옮긴 노션 공략. 본문 전체와 본문 속 이미지를 빠짐없이 한국어로 옮겼습니다.
- 용어: 챔피언·특성·아이템·증강 이름은 `data/glossary.json`(라이엇 세트 19 클라이언트 데이터 기준 공식 한국어)을 따릅니다.

## 파일

| 경로 | 내용 |
|---|---|
| `data/decks.json` | 덱·공략 데이터 (메타데이터 + `decks` 배열) |
| `data/glossary.json` | 세트 19 공식 한국어 용어집 |
| `images/` | `decks.json`이 참조하는 이미지 (저장소 기준 상대 경로) |

원본 데이터: https://raw.githubusercontent.com/robinade/tft-decks-archive/main/data/decks.json

## `decks.json` 구조

- 최상위: `updated_at`, `set_name`, `patches`, `sources`, `total_decks`, `counts`, `terminology`, `notes`, `decks`
- 각 덱: `id`, `source_handle`, `source_name`, `source_type`(`deck_card` | `notion_guide` | `tier_poll` | `patch_note`), `title_ko`, `title_original`, `patch`, `posted_at`(KST), `x_url`, `external_links`, `summary_ko`, `body_ko`, `body_original`, `team_code`, `team_code_units_ko`, `champions_ko`, `traits_ko`, `poll`, `tier`, `images`, `guide_sections_ko`, `author_replies`, `metrics`
- `poll`: `question_ko`, `question_original`, `status`, `closes_at`, `total_votes`, `leading_option`, `leading_tier`, `options[{label, label_original, votes, pct}]`
- `images`: `{path, caption_ko, original_url}`
- `guide_sections_ko`(노션 공략): 순서대로 `{type: heading|subheading|paragraph|bullet|callout|image|divider, text_ko, text_original, image_path, caption_ko, link_url}`
- `author_replies`: `{posted_at, author_handle, kind, text_ko, text_original, reply_to_handle?, reply_to_text_ko?, reply_to_text_original?}`

## 참고

- 다른 사용자의 일반 댓글 전체는 X API 권한 제한으로 가져오지 못했습니다. 작성자가 직접 단 답글과 작성자가 답한 댓글만 담았습니다.
- `tier`는 작성자 투표에서 가장 많은 표를 받은 선택지가 S/A/B/C 티어일 때만 채웁니다.
- "팀 코드(Team Code)"는 공식 한국어 UI 표기를 확인하지 못해 영문을 함께 적었습니다.
