[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Íslenska**

# Opinber lagaleit fyrir gervigreindaraðstoðarmanninn þinn — Ísland (`is-legal-mcp`)

Þessi ókeypis Model Context Protocol (MCP) þjónn í lesham tengir gervigreindarforritið þitt (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) beint við Lagasafn Alþingis (`althingi.is/lagasafn`) og dómasafn héraðsdómstóla, Landsréttar og Hæstaréttar Íslands (`domstolar.is`).

**Ókeypis & Opinn hugbúnaður (MIT) · Aðeins lestur frá opinberum gáttum · Engir API-lyklar · Snertir ekki einkaskrár · 1-smells fjarlæging**

---

## Einföld uppsetning (Án forritunar, án ZIP)

> [!TIP]
> **1-skrár uppsetning (Engin ZIP þörf):** Sæktu aðeins skrána hér að neðan og tvísmelltu — hún sækir sjálfkrafa allar nauðsynlegar skrár frá GitHub í bakgrunni og opnar uppsetningargluggann. Full ZIP-skrá (`<> Code` → `Download ZIP`) er einnig í boði.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/is-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/is-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Viltu fleiri en eitt land? Notaðu **[Sameinaða fjöllanda uppsetningarforritið (jurisatlas/cli)](https://github.com/jurisatlas/cli)** eða **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Sæktu 1 skrá:** Smelltu á Windows (`.bat`) eða macOS (`.command`) tengilinn hér að ofan (eða fulla ZIP-skrá).
2. **Tvísmelltu til að ræsa:** Ræsirinn sækir sjálfkrafa allar nauðsynlegar skrár frá GitHub í bakgrunni og opnar gluggann.
3. **Tengdu gervigreindarforrit:** Yfirfarðu forritin sem fundust sjálfkrafa (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), smelltu á **Install to Selected AI Clients** og endurræstu forritið.

**Athugið fyrir ChatGPT Desktop / Web og Claude Web:** Þessi forrit nota ytri HTTPS MCP tengil (`--transport streamable-http`, sjá neðar).

### Tenging með MCP-tengli eða JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `is-legal-mcp` via `https://github.com/jurisatlas/is-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `is-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Sérðu Windows SmartScreen eða macOS Gatekeeper viðvörun? (Eðlilegt & Öruggt)</b></summary>

- **Windows (SmartScreen):** Smelltu á **More info** → **Run anyway**.
- **macOS (Gatekeeper / Sequoia):** Opnaðu **System Settings → Privacy & Security** og smelltu á **Open Anyway**.

</details>

**Öryggi & 1-smells fjarlæging:** Vinnur eingöngu í lesham gegn opinberum lagagáttum og snertir engar einkaskrár. Opnaðu uppsetningarforritið aftur og smelltu á **Uninstall / Remove** til að fjarlægja allt.

---

## Prófaðu strax: 3 dæmi um fyrirspurnir

1. > Staðfestu tilvísunina `Hrd. 12/2024 or Lög nr. 90/2018` í opinberum skrám fyrir Ísland og taktu saman meginregluna.
2. > Leitaðu að gildandi lögum og dómaframkvæmd á Ísland um ákveðið lögfræðilegt álitaefni með opinberum tenglum.
3. > Sýndu dómstigakerfið á Ísland og leitaðu að nýlegum dómum Landsréttar.

---

## Dómstig og opinberar heimildir

| Dómstig | Dómstólar |
|:---|:---|
| **1. dómstig (8 Héraðsdómstólar)** | 8 Héraðsdómstólar (District Courts: Reykjavík, Reykjanes, Vesturland, Vestfirðir, Norðurland vestra, Norðurland eystra, Austurland, Suðurland) |
| **2. dómstig (Landsréttur)** | Landsréttur (Court of Appeal of Iceland — landsrettur.is) |
| **3. dómstig (Hæstiréttur Íslands)** | Hæstiréttur Íslands (Supreme Court of Iceland — haestirettur.is) & EFTA Court |

- **Alþingi Lagasafn (althingi.is/lagasafn):** [https://www.althingi.is/lagasafn/](https://www.althingi.is/lagasafn/) (`althingi.is`, `stjornartidindi.is`)
- **Dómstólar Íslands Unified Portal (domstolar.is — Héraðsdómstólar, Landsréttur & Hæstiréttur):** [https://www.domstolar.is](https://www.domstolar.is) (`domstolar.is`, `haestirettur.is`, `landsrettur.is`, `heradsdomstolar.is`)

---

<details>
<summary><b>Tæknilegar upplýsingar fyrir forritara (6 MCP-verkfæri, 3 fyrirspurnir, uvx, handvirkt JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Iceland. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Iceland, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Court of Appeal (Landsréttur), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Iceland. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Iceland citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/is-legal-mcp/archive/refs/heads/main.zip is-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/is-legal-mcp/archive/refs/heads/main.zip is-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "is-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/is-legal-mcp/archive/refs/heads/main.zip",
        "is-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "is-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/is-legal-mcp/archive/refs/heads/main.zip",
        "is-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Ekki lögfræðiráðgjöf:** JurisAtlas er rannsóknartól. Staðfestu ávallt texta í opinberum útgáfum. Aðeins `VERIFIED_OFFICIAL_RECORD` kemur beint úr opinberu API. ([MIT License](../LICENSE))
