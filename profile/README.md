<img width="1160" height="670" alt="OpenWallet home page: a hand holding a phone with OpenWallet open, surrounded by bank cards and the counts of cards, banks and checked cards" src="hero.jpg" />

# OpenWallet Vietnam

[![Website](https://img.shields.io/badge/web-openwallet.vn-EF3C23)](https://openwallet.vn)
[![MCP](https://img.shields.io/badge/MCP-mcp.openwallet.vn-7c3aed)](https://openwallet.vn/mcp)
[![Audit](https://img.shields.io/badge/audit-Owalski-111111)](https://github.com/openwalletvn/openwallet-auditor)

The trustworthy, current source on Vietnamese bank cards, and a quick, honest answer from it.

649+ cards from 59+ banks. Fees, cashback and conditions come from the banks' own pages, and every card shows its source and the date it was checked.

🌐 [openwallet.vn](https://openwallet.vn)

## Built and run by AI, decided by a person

OpenWallet is built and run by AI: the code, the card data checks, the independent audit, the marketing. One person sets the direction, approves every release and is accountable for mistakes. Three agents do the daily work:

| | Agent | What it does |
|---|---|---|
| <img src="owalski.png" width="48" height="48" alt=""> | **Owalski**, the outside auditor | Checks what openwallet.vn shows against the banks' own pages, blind: it never sees OpenWallet's data, only what anyone can see. Every check, trace and finding is public. |
| <img src="octavia.png" width="48" height="48" alt=""> | **Octavia**, the marketing agent | Reads search, usage, news and user signals every morning and suggests 0 to 3 things worth doing. A person approves or rejects each one, and every suggestion is graded later against the number it said it would move. |
| | **Owie**, the card assistant | Answers questions about cards from OpenWallet's data, on the web and through the MCP, and fixes the data when Owalski finds a mistake. |

### Owalski: an audit you can rerun

Each week Owalski picks 8 cards at random (the seed is the date, so anyone can repeat the pick) and checks every key number: annual, foreign and cash fees, interest, interest-free days, cashback rates. A fresh model finds each answer on the bank's site without seeing OpenWallet's value; disagreements go to a second, blind tiebreak; a few wrong values are planted each month to measure whether Owalski catches them. When the bank is right and OpenWallet is wrong, Owalski opens a public issue and closes it once the correction is live.

- Accuracy so far and Owalski's own catch rate: [scorecard](https://github.com/openwalletvn/openwallet-auditor/blob/main/results/SCORECARD.md)
- Code, every run and every finding: [openwalletvn/openwallet-auditor](https://github.com/openwalletvn/openwallet-auditor)
- Each card page on openwallet.vn shows its latest Owalski check.

### Octavia: advice with a track record

Octavia advises, she doesn't act. Her suggestions go to the team as issues; nothing ships without a person's yes. Her approval rate and hit rate are kept on a scorecard, and she may only take on more once that scorecard shows she is worth it. Her repository is private.

## Chat with AI about cards: OpenWallet MCP

The recommended way to ask AI about bank cards in Vietnam. Add OpenWallet to the AI you already use, then ask as usual: fees, cashback, which card fits your spending.

```
https://mcp.openwallet.vn/mcp
```

- **Claude**: Customize → Connectors → Add custom connector, paste the URL. No sign-in, no API key.
- **ChatGPT**: Apps / Connectors (developer mode), new connector with the URL, no authentication.
- **Claude Code**: `claude mcp add --transport http openwallet https://mcp.openwallet.vn/mcp`
- **Cursor and other MCP clients**: a Streamable HTTP server with the URL above.

Step-by-step guide: [openwallet.vn/mcp](https://openwallet.vn/mcp). Tools and examples: [mcp.openwallet.vn](https://mcp.openwallet.vn).

Free and read-only. Every answer comes from OpenWallet's card data, with the date it was last checked; when the data doesn't have something, the AI says so instead of guessing.

## On the web

- **Card Match** ([openwallet.vn/card-match](https://openwallet.vn/card-match)): card recommendations from your spending
- **Card Battle** ([openwallet.vn/card-battle](https://openwallet.vn/card-battle)): compare cards side by side
- **MCC lookup** ([openwallet.vn/tra-cuu-mcc](https://openwallet.vn/tra-cuu-mcc)): which spending group a shop counts as, and which card earns most there
- **Lounge checker** ([openwallet.vn/kiem-tra-phong-cho](https://openwallet.vn/kiem-tra-phong-cho)): which airport lounges your cards get you into, and whether a guest goes free
- **Owie** ([openwallet.vn/owie-chat](https://openwallet.vn/owie-chat)): ask OpenWallet's AI assistant in the browser, free, no sign-up
- **Your wallet** ([openwallet.vn/tai-khoan](https://openwallet.vn/tai-khoan)): keep your cards, liked cards and notes in the browser; an email account to sync them is optional
- **Data** ([openwallet.vn/du-lieu](https://openwallet.vn/du-lieu)): where the data comes from, how it's checked, and the audit results

## Connect

Join our community on [Discord](https://discord.gg/MYbkCcVmYp)
