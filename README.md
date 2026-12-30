# draw-fyi · EdgeSketch Agent Skills

Turn an architecture brief into a private, editable diagram on [draw.fyi](https://draw.fyi/). Find a template, verify the component IDs and preview the layout before saving.

[Read the skill](skills/draw-fyi/SKILL.md) · [MCP Portal](https://draw.fyi/mcp) · [REST API](https://draw.fyi/developers) · [Download ZIP](https://draw.fyi/skills/draw-fyi.zip)

## Cloudflare Architecture Review

Review a redacted architecture description or diagram before deployment. Trace request paths, separate evidence from assumptions, and prioritize changes to origin protection, cache isolation, WAF rules, Workers, reliability and cost. This review requires no Cloudflare account or token. Connecting EdgeSketch is optional for drawing the proposed design.

```sh
npx skills add sycu8/draw-fyi-skill --skill cloudflare-architecture-review
```

> Review WAF → Workers → D1. A Worker caches private invoices by URL. Which checks should come before release?

[Read the review skill](skills/cloudflare-architecture-review/SKILL.md) · [Installation guide](https://draw.fyi/skills#cloudflare-architecture-review) · [Review ZIP](https://draw.fyi/skills/cloudflare-architecture-review.zip)

## Install the diagram skill

Run this command in your project and select your agent.

```sh
npx skills add sycu8/draw-fyi-skill --skill draw-fyi
```

For a specific agent, append `-a codex`, `-a claude-code` or `-a cursor`. Add `-g` for a user-wide installation. You can also copy the [draw-fyi folder](skills/draw-fyi/) to your client's skills directory.

## Connect to EdgeSketch

1. Open [MCP Portal](https://draw.fyi/mcp) and sign in to your diagram library. Issue a token for your agent. Leave private creation off for previews.
2. Add a Streamable HTTP MCP connection to `https://draw.fyi/mcp`. Configure the Authorization header as `Bearer <token>` through your client's secure credentials settings. The skill contains instructions only. Installing it does not grant access.
3. Start with a preview. To save an editable diagram, enable private creation when issuing the token. Open the returned link in the same library.

Keep tokens out of chat, commits, prompts and screenshots. Revoke unused tokens in the portal.

## Try it

> Use draw-fyi to preview a request flowing through Cloudflare WAF and Workers to D1. Explain the direction of each arrow. Do not save yet.

> Find two API protection templates. Compare their trust boundaries and recommend one for a public banking API.

> Save the reviewed design once as a private diagram and return its editor link.

The skill uses the EdgeSketch catalog, validation, layout, preview and private creation tools. It cannot edit existing files, publish diagrams or provision infrastructure. Preview calls and save attempts share the library's quota.

## Hướng dẫn tiếng Việt

[Xem hướng dẫn theo từng agent](https://draw.fyi/vi/skills). Để rà soát kiến trúc Cloudflare, chọn `cloudflare-architecture-review` và cung cấp mô tả đã ẩn dữ liệu nhạy cảm. Skill này không thay đổi cấu hình. Để tạo sơ đồ, chọn `draw-fyi`.

Chạy lệnh cài đặt ở trên, chọn agent rồi mở [MCP Portal tiếng Việt](https://draw.fyi/mcp?lang=vi). Tạo token riêng cho agent và kết nối MCP qua `https://draw.fyi/mcp`. Chỉ bật quyền tạo sơ đồ riêng khi cần lưu.

> Dùng draw-fyi tìm mẫu bảo vệ API, vẽ luồng WAF → Workers → D1 và giải thích từng kết nối. Chỉ xem trước.

> Lưu bản vừa duyệt vào thư viện riêng và gửi tôi đường dẫn chỉnh sửa.
