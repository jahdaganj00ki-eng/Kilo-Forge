# Kilo Forge — Vollständiger Implementierungsplan

> Stand: 2026-07-15 | Basis: [github.com/Kilo-Org/kilocode](https://github.com/Kilo-Org/kilocode)

---

## Inhaltsverzeichnis

1. [Architektur-Überblick](#1-architektur-überblick)
2. [Schritt 1: Repository klonen & umbenennen](#2-schritt-1-repository-klonen--umbenennen)
3. [Schritt 2: Icons](#3-schritt-2-icons)
4. [Schritt 3: Secondary Side Bar](#4-schritt-3-secondary-side-bar)
5. [Schritt 4: AccountManager](#5-schritt-4-accountmanager)
6. [Schritt 5: Kiro Provider](#6-schritt-5-kiro-provider)
7. [Schritt 6: Agnes AI & Puter.js Provider](#7-schritt-6-agnes-ai--puterjs-provider)
8. [Schritt 7: LearningEngine (Autonomes Lernsystem)](#8-schritt-7-learningengine-autonomes-lernsystem)
9. [Schritt 8: SkillMcpDiscovery (Auto-Discovery)](#9-schritt-8-skillmcpdiscovery-auto-discovery)
10. [Schritt 9: Account-UI in Settings](#10-schritt-9-account-ui-in-settings)
11. [Schritt 10: Build & VSIX](#11-schritt-10-build--vsix)
12. [Bekannte Einschränkungen](#12-bekannte-einschränkungen)
13. [Anhang: Dateistruktur neuer Dateien](#13-anhang-dateistruktur-neuer-dateien)

---

## 1. Architektur-Überblick

kilo-code ist ein Fork von `opencode-ai/opencode` und hat eine **zweistufige Architektur**:

```
┌─────────────────────────────────────────────────────────┐
│  VS Code Extension  packages/kilo-vscode/               │
│  • Webview (React)                                      │
│  • Settings-Panel                                       │
│  • SSE-Event-Listener                                   │
│  • AccountManager, LearningEngine, SkillMcpDiscovery    │
└────────────────────────┬────────────────────────────────┘
                         │ HTTP + SSE (localhost:{port})
                         │ Passwort-gesichert
┌────────────────────────▼────────────────────────────────┐
│  CLI Backend  packages/opencode/                        │
│  • AI-Engine (Effect.ts + @opencode-ai/core)            │
│  • Provider-System (kilo.json)                          │
│  • MCP-Hub (kilo.json mcp-Sektion)                      │
│  • Terminal-Ausführung                                  │
│  • SSE-Events → Terminal-Output, Tool-Results           │
└─────────────────────────────────────────────────────────┘
```

### Wichtige Dateien & Konzepte

| Datei | Zweck |
|---|---|
| `packages/kilo-vscode/package.json` | Extension-Manifest (IDs, viewsContainers, Icons) |
| `packages/kilo-vscode/src/constants.ts` | `EXTENSION_DISPLAY_NAME` |
| `packages/kilo-vscode/src/services/cli-backend/connection-service.ts` | SSE-Event-Empfang |
| `packages/opencode/src/kilocode/provider/provider.ts` | Custom Provider Loader (Effect.ts) |
| `~/.kilo-forge/kilo.json` | API-Keys, Provider-Config, MCP-Config, Instructions |
| `~/.kilo-forge/accounts.json` | Multi-Account-Metadaten |

---

## 2. Schritt 1: Repository klonen & umbenennen

### 2.1 Klonen

```bash
cd "c:\Users\JahDaGanj\Kilo Forge"
git clone https://github.com/Kilo-Org/kilocode "Kilo Forge"
cd "Kilo Forge"
```

### 2.2 Umbenennung — vollständige Dateiliste

#### `packages/kilo-vscode/package.json`

| Feld | Alt | Neu |
|---|---|---|
| `name` | `kilo-code` | `kilo-forge` |
| `publisher` | `kilocode` | `kiloforge` |
| `displayName` | `Kilo Code` | `Kilo Forge` |
| `description` | beliebig | `Kilo Forge — AI Coding Assistant` |

#### `packages/kilo-vscode/src/constants.ts`

```typescript
// Alt:
export const EXTENSION_DISPLAY_NAME = "Kilo Code"
// Neu:
export const EXTENSION_DISPLAY_NAME = "Kilo Forge"
```

#### `packages/kilo-vscode/package.json` — contributes IDs

```json
// Alt:
"viewsContainers": { "activitybar": [{ "id": "kilo-code-ActivityBar" }] }
"views": { "kilo-code-ActivityBar": [{ "id": "kilo-code.SidebarProvider" }] }

// Neu:
"viewsContainers": { "secondarySideBar": [{ "id": "kilo-forge-secondary" }] }
"views": { "kilo-forge-secondary": [{ "id": "kilo-forge.SidebarProvider" }] }
```

#### Alle TypeScript-Dateien — String-Suche & Ersetzung

```bash
# Alle Vorkommen finden:
grep -r "kilo-code-ActivityBar" packages/kilo-vscode/src/
grep -r "kilo-code.SidebarProvider" packages/kilo-vscode/src/
grep -r "kilocode.kilo-code" packages/kilo-vscode/src/
```

Ersetzungen (in allen gefundenen Dateien):
- `"kilo-code-ActivityBar"` → `"kilo-forge-secondary"`
- `"kilo-code.SidebarProvider"` → `"kilo-forge.SidebarProvider"`
- `"kilocode.kilo-code"` → `"kiloforge.kilo-forge"`

---

## 3. Schritt 2: Icons

### Quelldateien (bereitgestellt)

```
c:\Users\JahDaGanj\Kilo Forge\Kilo Forge\Icons\
├── Gemini_Generated_Image_i1etw4i1etw4i1et_1.svg    ← Side Bar Icon
├── Gemini_Generated_Image_i1etw4i1etw4i1et_1.png    ← Marketplace/Extension Icon
└── Gemini_Generated_Image_i1etw4i1etw4i1et_1_multi.ico  ← Windows App Icon
```

### Ziel

```
packages/kilo-vscode/assets/icons/
├── kilo-forge.svg   ← kopiert + umbenannt
├── kilo-forge.png   ← kopiert + umbenannt
└── kilo-forge.ico   ← kopiert + umbenannt
```

### package.json Anpassungen

```json
{
  "icon": "assets/icons/kilo-forge.png",
  "contributes": {
    "viewsContainers": {
      "secondarySideBar": [{
        "id": "kilo-forge-secondary",
        "title": "Kilo Forge",
        "icon": "assets/icons/kilo-forge.svg"
      }]
    }
  }
}
```

---

## 4. Schritt 3: Secondary Side Bar

### Änderung in `packages/kilo-vscode/package.json`

```json
// VORHER — öffnet links in der Activity Bar:
"contributes": {
  "viewsContainers": {
    "activitybar": [{
      "id": "kilo-code-ActivityBar",
      "title": "Kilo Code",
      "icon": "assets/icons/kilo-light.png",
      "darkIcon": "assets/icons/kilo-dark.png"
    }]
  },
  "views": {
    "kilo-code-ActivityBar": [{
      "type": "webview",
      "id": "kilo-code.SidebarProvider",
      "name": "Kilo Code"
    }]
  }
}

// NACHHER — öffnet rechts in der Secondary Side Bar:
"contributes": {
  "viewsContainers": {
    "secondarySideBar": [{
      "id": "kilo-forge-secondary",
      "title": "Kilo Forge",
      "icon": "assets/icons/kilo-forge.svg"
    }]
  },
  "views": {
    "kilo-forge-secondary": [{
      "type": "webview",
      "id": "kilo-forge.SidebarProvider",
      "name": "Kilo Forge"
    }]
  }
}
```

**Ergebnis:** Extension öffnet sich automatisch rechts. Der Explorer bleibt links in der Primary Side Bar — kein weiterer Eingriff nötig. `engines.vscode` ist bereits `^1.105.1` (secondarySideBar seit 1.64 unterstützt).

---

## 5. Schritt 4: AccountManager

### 5.1 Architektur

Da kilo-code API-Keys in `kilo.json` (Dateisystem) statt in `vscode.SecretStorage` speichert, verwaltet der AccountManager **zwei Schichten**:

```
~/.kilo-forge/accounts.json     ← Metadaten (Namen, Priority, modelLock, Strategien)
~/.kilo-forge/kilo.json         ← API-Keys/Tokens (aktiver Account wird hierhin geschrieben)
```

### 5.2 Datei: `packages/kilo-vscode/src/services/AccountManager.ts`

#### Interface-Definitionen

```typescript
export interface ProviderAccount {
  id: string                          // UUID v4
  provider: string                    // "anthropic" | "openai" | "kiro" | "puter" | "agnes-ai" | ...
  authType: "apikey" | "oauth" | "access_token" | "api_key"
  name: string                        // Anzeigename
  email?: string                      // Aus OAuth-Token extrahiert
  priority: number                    // 1 = höchste Priorität
  isActive: boolean                   // false = wird nie gewählt
  createdAt: string                   // ISO 8601
  updatedAt: string                   // ISO 8601
  testStatus?: "active" | "unavailable"
  lastError?: string
  lastErrorAt?: string
  backoffLevel?: number               // Exponentieller Backoff-Zähler
  consecutiveUseCount?: number        // Für Round-Robin sticky
  lastUsedAt?: string                 // Für Round-Robin
  providerSpecificData?: Record<string, unknown>  // z.B. profileArn für Kiro
  [key: string]: unknown              // modelLock_${model} Felder
}

export interface AccountSecret {
  accessToken?: string
  refreshToken?: string
  apiKey?: string
  idToken?: string
  clientId?: string        // Für Kiro IDC
  clientSecret?: string    // Für Kiro IDC
}

export type FallbackStrategy = "fill-first" | "round-robin"

export interface SelectedCredentials {
  connectionId: string
  connectionName: string
  apiKey?: string
  accessToken?: string
  refreshToken?: string
  idToken?: string
  expiresAt?: string
  providerSpecificData?: Record<string, unknown>
}
```

#### Storage-Schlüssel

```typescript
const ACCOUNTS_FILE = path.join(os.homedir(), ".kilo-forge", "accounts.json")
const KILO_JSON_FILE = path.join(os.homedir(), ".kilo-forge", "kilo.json")
const STRATEGY_KEY = "fallbackStrategy"   // In accounts.json settings-Sektion
```

#### Backoff-Tabelle (aus 9router)

```typescript
const BACKOFF_COOLDOWNS_MS = [
  30_000,      // Level 0→1: 30 Sek
  60_000,      // Level 1→2: 1 Min
  300_000,     // Level 2→3: 5 Min
  900_000,     // Level 3→4: 15 Min
  3_600_000,   // Level 4+: 1 Std (Maximum)
]

function shouldFallback(status: number): boolean {
  return status === 429 || status === 401 || status === 403 || status >= 500
}

function getCooldownMs(status: number, backoffLevel: number): number {
  if (status === 401 || status === 403) return 3_600_000  // 1h — dauerhaft bis manuell entsperrt
  return BACKOFF_COOLDOWNS_MS[Math.min(backoffLevel, BACKOFF_COOLDOWNS_MS.length - 1)]
}
```

#### Mutex (Race-Condition-Schutz)

```typescript
private mutex = Promise.resolve()

private async withMutex<T>(fn: () => Promise<T>): Promise<T> {
  const current = this.mutex
  let resolve!: () => void
  this.mutex = new Promise(r => { resolve = r })
  try {
    await current
    return await fn()
  } finally {
    resolve()
  }
}
```

#### Dedup-Logik (aus 9router übernommen)

```typescript
// OAuth: gleiche Email + gleicher Username → Update statt Duplikat
// API-Key: gleicher Name → Update statt Duplikat
// Access-Token: immer neuer Eintrag
private findExisting(all: ProviderAccount[], data: Partial<ProviderAccount>): ProviderAccount | undefined {
  if (data.authType === "oauth" && data.email) {
    return all.find(c => {
      if (c.authType !== "oauth" || c.email !== data.email) return false
      const incomingUsername = (data.providerSpecificData as any)?.username
      const existingUsername = (c.providerSpecificData as any)?.username
      if (incomingUsername && existingUsername) return incomingUsername === existingUsername
      if (incomingUsername || existingUsername) return false
      return true
    })
  }
  if (data.authType === "apikey" && data.name) {
    return all.find(c => c.authType === "apikey" && c.name === data.name)
  }
  return undefined
}
```

#### Credential-Auswahl (Kernlogik)

```typescript
async getCredentials(
  provider: string,
  model?: string,
  excludeIds: Set<string> = new Set(),
  preferredId?: string
): Promise<SelectedCredentials | { allRateLimited: true; retryAfter: string } | null> {
  return this.withMutex(async () => {
    const accounts = await this.load()
    const all = accounts.filter(a => a.provider === provider && a.isActive)
    if (all.length === 0) return null

    const now = Date.now()
    const available = all.filter(a => {
      if (excludeIds.has(a.id)) return false
      if (model) {
        const lock = a[`modelLock_${model}`] as string | undefined
        const lockAll = a["modelLock___all"] as string | undefined
        if (lock && new Date(lock).getTime() > now) return false
        if (lockAll && new Date(lockAll).getTime() > now) return false
      }
      return true
    })

    if (available.length === 0) {
      const earliest = all
        .map(a => a[`modelLock_${model}`] as string | undefined)
        .filter(Boolean).sort()[0]
      if (earliest) return { allRateLimited: true, retryAfter: earliest }
      return null
    }

    let selected: ProviderAccount
    if (preferredId) {
      selected = available.find(a => a.id === preferredId) ?? available[0]
    } else if (this.getStrategy(provider) === "round-robin") {
      selected = await this.roundRobin(available, provider)
    } else {
      selected = available[0]  // fill-first: niedrigste priority zuerst
    }

    const secret = await this.getSecret(selected.id)
    return {
      connectionId: selected.id,
      connectionName: selected.name || selected.email || selected.id,
      ...secret,
      providerSpecificData: selected.providerSpecificData,
    }
  })
}
```

#### kilo.json Integration (aktiver Account)

```typescript
async setActiveInKiloJson(provider: string, credentials: SelectedCredentials): Promise<void> {
  const kiloJson = await this.readKiloJson()

  if (credentials.apiKey) {
    kiloJson.providers = kiloJson.providers ?? {}
    kiloJson.providers[provider] = {
      ...kiloJson.providers[provider],
      apiKey: credentials.apiKey,
    }
  }

  // Für Kiro: accessToken + profileArn
  if (provider === "kiro") {
    kiloJson.providers = kiloJson.providers ?? {}
    kiloJson.providers.kiro = {
      apiKey: credentials.accessToken,
      profileArn: credentials.providerSpecificData?.profileArn,
    }
  }

  await this.writeKiloJsonAtomic(kiloJson)
}

private async writeKiloJsonAtomic(data: unknown): Promise<void> {
  const tmpFile = KILO_JSON_FILE + ".tmp"
  await fs.writeFile(tmpFile, JSON.stringify(data, null, 2), "utf-8")
  await fs.rename(tmpFile, KILO_JSON_FILE)  // Atomarer Swap
}
```

---

## 6. Schritt 5: Kiro Provider

### 6.1 Kiro-Übersicht

Kiro ist ein AWS-Dienst (CodeWhisperer / Q Developer). Er unterstützt 3 Auth-Methoden, die alle in kilo-forge implementiert werden.

### 6.2 Auth-Methode 1: Auto-Import (empfohlen)

9router hat entdeckt: Kiro IDE speichert Tokens lokal. Kilo Forge liest sie automatisch ohne OAuth-Dance.

```typescript
// Datei: packages/kilo-vscode/src/services/kiro/KiroAutoImport.ts

const KIRO_TOKEN_PATHS = [
  path.join(os.homedir(), ".aws", "sso", "cache", "kiro-auth-token.json"),
]

const KIRO_PROFILE_PATHS = [
  path.join(process.env.APPDATA ?? "", "Kiro", "User", "globalStorage", "kiro.kiroagent", "profile.json"),
  path.join(os.homedir(), ".config", "Kiro", "User", "globalStorage", "kiro.kiroagent", "profile.json"),
]

export async function tryAutoImportKiro(): Promise<KiroImportResult | null> {
  let refreshToken: string | null = null
  let clientId: string | null = null
  let clientSecret: string | null = null

  for (const tokenPath of KIRO_TOKEN_PATHS) {
    try {
      const data = JSON.parse(await fs.readFile(tokenPath, "utf-8"))
      // Kiro Refresh-Tokens beginnen mit "aorAAAAAG":
      if (data.refreshToken?.startsWith("aorAAAAAG")) {
        refreshToken = data.refreshToken
        // IDC-Token: clientId/clientSecret aus verknüpfter Datei auflösen
        if (data.clientIdHash) {
          const clientFile = path.join(path.dirname(tokenPath), `${data.clientIdHash}.json`)
          try {
            const clientData = JSON.parse(await fs.readFile(clientFile, "utf-8"))
            clientId = clientData.clientId
            clientSecret = clientData.clientSecret
          } catch { /* Kein Client-File — kein Problem */ }
        }
        break
      }
    } catch { continue }
  }

  if (!refreshToken) return null

  // profileArn aus Kiro IDE lesen
  let profileArn: string | null = null
  for (const profilePath of KIRO_PROFILE_PATHS) {
    try {
      const data = JSON.parse(await fs.readFile(profilePath, "utf-8"))
      if (data.arn) {
        // Region auf us-east-1 normalisieren (Runtime-Gateway-Anforderung):
        profileArn = data.arn.replace(/arn:aws:codewhisperer:[^:]+:/, "arn:aws:codewhisperer:us-east-1:")
        break
      }
    } catch { continue }
  }

  return { refreshToken, clientId, clientSecret, profileArn }
}
```

### 6.3 Auth-Methode 2: Builder-ID Device Code (AWS OIDC)

```typescript
// Datei: packages/kilo-vscode/src/services/kiro/KiroDeviceCode.ts

const KIRO_OIDC = {
  registerClientUrl: "https://oidc.us-east-1.amazonaws.com/client/register",
  deviceAuthUrl:     "https://oidc.us-east-1.amazonaws.com/device_authorization",
  tokenUrl:          "https://oidc.us-east-1.amazonaws.com/token",
  clientName:        "kiro-oauth-client",
  clientType:        "public",
  scopes:            ["codewhisperer:completions", "codewhisperer:analysis", "codewhisperer:conversations"],
  grantTypes:        ["urn:ietf:params:oauth:grant-type:device_code", "refresh_token"],
  issuerUrl:         "https://identitycenter.amazonaws.com/ssoins-722374e8c3c8e6c6",
  startUrl:          "https://view.awsapps.com/start",
}

export async function startKiroDeviceCodeFlow(): Promise<KiroDeviceCodeSession> {
  // Schritt 1: Client dynamisch registrieren (kein statischer Client-ID nötig):
  const clientReg = await fetch(KIRO_OIDC.registerClientUrl, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      clientName: KIRO_OIDC.clientName,
      clientType: KIRO_OIDC.clientType,
      scopes: KIRO_OIDC.scopes,
      grantTypes: KIRO_OIDC.grantTypes,
      issuerUrl: KIRO_OIDC.issuerUrl,
    })
  }).then(r => r.json())
  // Antwort: { clientId, clientSecret, clientIdCreatedAt, clientSecretExpiresAt }

  // Schritt 2: Device Code anfordern:
  const deviceAuth = await fetch(KIRO_OIDC.deviceAuthUrl, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Basic ${Buffer.from(`${clientReg.clientId}:${clientReg.clientSecret}`).toString("base64")}`,
    },
    body: JSON.stringify({
      clientId: clientReg.clientId,
      clientSecret: clientReg.clientSecret,
      startUrl: KIRO_OIDC.startUrl,
      scopes: KIRO_OIDC.scopes,
    })
  }).then(r => r.json())
  // Antwort: { deviceCode, userCode, verificationUri, verificationUriComplete, expiresIn, interval }

  // User-Code im Browser öffnen:
  vscode.env.openExternal(vscode.Uri.parse(deviceAuth.verificationUriComplete))

  return { clientReg, deviceAuth }
}

export async function pollKiroDeviceCode(session: KiroDeviceCodeSession): Promise<KiroTokenResult> {
  const { clientReg, deviceAuth } = session
  while (true) {
    await sleep(deviceAuth.interval * 1000)
    const result = await fetch(KIRO_OIDC.tokenUrl, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        clientId: clientReg.clientId,
        clientSecret: clientReg.clientSecret,
        deviceCode: deviceAuth.deviceCode,
        grantType: "urn:ietf:params:oauth:grant-type:device_code",
      })
    }).then(r => r.json())

    if (result.access_token) {
      const profileArn = await resolveKiroProfileArn(result.access_token)
      return { ...result, profileArn }
    }
    if (result.error === "authorization_pending") continue
    if (result.error === "slow_down") { await sleep(5000); continue }
    throw new Error(result.error_description ?? result.error)
  }
}
```

### 6.4 Auth-Methode 3: API-Key

```typescript
// Datei: packages/kilo-vscode/src/services/kiro/KiroApiKey.ts
export async function validateKiroApiKey(apiKey: string, region = "us-east-1"): Promise<{ profileArn: string }> {
  const res = await fetch(
    `https://q.${region}.amazonaws.com/ListAvailableModels?origin=AI_EDITOR`,
    { headers: { "Authorization": `Bearer ${apiKey}` } }
  )
  if (!res.ok) throw new Error(`Kiro API Key ungültig: ${res.status}`)
  const data = await res.json()
  const profileArn = data.profiles?.[0]?.arn ?? data.profileArn
  if (!profileArn) throw new Error("Kein profileArn gefunden")
  return { profileArn: profileArn.replace(/arn:aws:codewhisperer:[^:]+:/, "arn:aws:codewhisperer:us-east-1:") }
}
```

### 6.5 Token-Refresh

```typescript
export async function refreshKiroToken(
  refreshToken: string,
  clientId: string,
  clientSecret: string
): Promise<KiroTokenResult> {
  const result = await fetch(KIRO_OIDC.tokenUrl, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      clientId,
      clientSecret,
      refreshToken,
      grantType: "refresh_token",
    })
  }).then(r => r.json())
  if (!result.access_token) throw new Error("Refresh fehlgeschlagen: " + result.error)
  return result
}
// Wird aufgerufen wenn: new Date(expiresAt).getTime() - 5 * 60 * 1000 < Date.now()
```

### 6.6 Kiro API Call

```typescript
const KIRO_ENDPOINTS = [
  "https://runtime.us-east-1.kiro.dev/generateAssistantResponse",
  "https://codewhisperer.us-east-1.amazonaws.com/generateAssistantResponse",
  "https://q.us-east-1.amazonaws.com/generateAssistantResponse",
]

export async function* callKiro(
  accessToken: string,
  profileArn: string,
  messages: Message[],
): AsyncGenerator<string> {
  const body = {
    profileArn,
    conversationState: {
      chatTriggerType: "MANUAL",
      currentMessage: {
        userInputMessage: {
          content: messages[messages.length - 1].content,
          userInputMessageContext: { useRelevantDocuments: false }
        }
      },
      history: messages.slice(0, -1).map((pair, i, arr) =>
        i % 2 === 0 ? {
          humanTurn: { content: pair.content },
          aiTurn: { content: arr[i + 1]?.content ?? "" }
        } : null
      ).filter(Boolean)
    }
  }

  for (const endpoint of KIRO_ENDPOINTS) {
    const res = await fetch(endpoint, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${accessToken}`,
      },
      body: JSON.stringify(body),
    })
    if (!res.ok) continue
    yield* parseKiroEventStream(res)
    return
  }
  throw new Error("Alle Kiro-Endpunkte nicht erreichbar")
}

async function* parseKiroEventStream(response: Response): AsyncGenerator<string> {
  const reader = response.body!.getReader()
  const decoder = new TextDecoder()
  let buffer = ""

  while (true) {
    const { done, value } = await reader.read()
    if (done) break
    buffer += decoder.decode(value, { stream: true })
    // JSON-Payloads aus dem AWS Event-Stream extrahieren:
    const matches = [...buffer.matchAll(/"content"\s*:\s*"((?:[^"\\]|\\.)*)"/g)]
    for (const match of matches) {
      const text = JSON.parse(`"${match[1]}"`)
      if (text) yield text
    }
    if (matches.length > 0) buffer = ""
  }
}
```

### 6.7 Custom Loader (Effect.ts Integration)

```typescript
// Datei: packages/opencode/src/kilocode/provider/kiro-loader.ts
// Nach dem Muster von github-copilot-enterprise in provider.ts

export const kiroCustomLoader = (dep: CustomDep): CustomLoader =>
  Effect.fnUntraced(function* (input: any) {
    const authData = yield* dep.auth("kiro")
    if (!authData?.accessToken || !authData?.providerSpecificData?.profileArn) {
      return { autoload: false }
    }
    return {
      autoload: true,
      async getModel(_sdk: any, modelID: string) {
        return createKiroModel(authData.accessToken, authData.providerSpecificData.profileArn, modelID)
      },
      options: { profileArn: authData.providerSpecificData.profileArn },
    }
  })
```

Registrierung in `packages/opencode/src/kilocode/provider/provider.ts`:
```typescript
// In kiloCustomLoaders() ergänzen:
"kiro": kiroCustomLoader(dep),
```

---

## 7. Schritt 6: Agnes AI & Puter.js Provider

Agnes AI und Puter sind vollständig OpenAI-kompatibel. Der bestehende opencode `openai-compatible`-Loader übernimmt alles — nur `baseURL` + `apiKey` in `kilo.json` nötig.

### Agnes AI

```typescript
// packages/kilo-vscode/src/services/providers/AgnesAiProvider.ts
export const AGNES_AI_BASE_URL = "https://apihub.agnes-ai.com/v1"
export const AGNES_AI_MODELS = [
  { id: "agnes-2.0-flash",       name: "Agnes 2.0 Flash",       contextWindow: 512_000, supportsStreaming: true  },
  { id: "agnes-image-2.1-flash", name: "Agnes Image 2.1 Flash", contextWindow: 8_000,   supportsStreaming: false },
  { id: "agnes-image-2.0-flash", name: "Agnes Image 2.0 Flash", contextWindow: 8_000,   supportsStreaming: false },
]
// AccountManager schreibt beim Aktivieren:
// kilo.json providers["agnes-ai"] = { baseURL: AGNES_AI_BASE_URL, apiKey: "..." }
```

### Puter.js

```typescript
// packages/kilo-vscode/src/services/providers/PuterProvider.ts
export const PUTER_BASE_URL = "https://api.puter.com/puterai/openai/v1"
export const PUTER_MODELS_URL = "https://api.puter.com/puterai/chat/models"

export const PUTER_DEFAULT_MODELS = [
  { id: "claude-sonnet-4-6", name: "Claude Sonnet 4.6 (via Puter)", contextWindow: 200_000 },
  { id: "gpt-4o",            name: "GPT-4o (via Puter)",            contextWindow: 128_000 },
  { id: "gemini-3.5-flash",  name: "Gemini 3.5 Flash (via Puter)",  contextWindow: 1_048_576 },
]

export async function fetchPuterModels(): Promise<typeof PUTER_DEFAULT_MODELS> {
  try {
    const data = await fetch(PUTER_MODELS_URL).then(r => r.json())
    return data.map((m: any) => ({ id: m.id, name: `${m.name} (via Puter)`, contextWindow: m.context ?? 128_000 }))
  } catch { return PUTER_DEFAULT_MODELS }
}
// Auth: PAT von puter.com/dashboard → kilo.json providers["puter"] = { baseURL, apiKey: PAT }
```

---

## 8. Schritt 7: LearningEngine (Autonomes Lernsystem)

| Aspekt | Entscheidung |
|---|---|
| Storage | `~/.kilo-forge/learned-rules.json` |
| Auslöser | SSE-Events (`terminal.output`, `tool.result`) |
| Erkennung | Eingebaute Pattern (0 LLM-Kosten) + LLM für Unbekanntes |
| Anwendung | Pre-Processing + kilo.json `instructions`-Injektion |
| Konfidenz | Erfolg: +0.1 / Misserfolg: -0.2 / archiviert unter 0.1 |
| Transparenz | Read-only Settings-Sektion + Notification |

### Eingebaute Muster

```typescript
const KNOWN_PATTERNS = [
  { errorRegex: /['"`]&&['"`]\s+is not recognized/i,   description: "PowerShell: && → ;",              fix: { pattern: " && ",     replacement: " ; " } },
  { errorRegex: /['"`]\|\|['"`]\s+is not recognized/i, description: "PowerShell: || → ; if-Block",      fix: { pattern: " || ",     replacement: " ; if ($LASTEXITCODE -ne 0) { " } },
  { errorRegex: /export.*is not recognized/i,          description: "PowerShell: export → $env:",       fix: { pattern: "export ",  replacement: "$env:" } },
  { errorRegex: /rm.*-rf.*is not recognized/i,         description: "PowerShell: rm -rf → Remove-Item", fix: { pattern: "rm -rf",   replacement: "Remove-Item -Recurse -Force" } },
  { errorRegex: /grep.*is not recognized/i,            description: "PowerShell: grep → Select-String", fix: { pattern: "grep ",    replacement: "Select-String " } },
  { errorRegex: /mkdir.*-p.*is not recognized/i,       description: "PowerShell: mkdir -p → New-Item",  fix: { pattern: "mkdir -p ",replacement: "New-Item -ItemType Directory -Force -Path " } },
  { errorRegex: /cat\s+\S+.*is not recognized/i,       description: "PowerShell: cat → Get-Content",    fix: { pattern: "cat ",     replacement: "Get-Content " } },
]
```

### SSE-Hook

```typescript
connectionService.onEventFiltered(
  (event) => ["terminal.output", "tool.result", "shell.error"].includes(event.type),
  async (event) => {
    if ((event.exitCode ?? 0) !== 0 && event.output) {
      await learningEngine.onCommandResult(event.command ?? "", event.exitCode, event.output, event.workspacePath)
    } else if (event.exitCode === 0 && event.command) {
      await learningEngine.onSuccess(event.command)
    }
  }
)
```

### Pre-Processing & kilo.json-Injektion

```typescript
preprocessCommand(command: string): string {
  for (const rule of this.getActiveRules().sort((a, b) => b.confidence - a.confidence)) {
    command = command.replace(new RegExp(rule.fix.pattern, "g"), rule.fix.replacement)
  }
  return command
}

async syncToKiloJson(): Promise<void> {
  const top = this.getActiveRules().slice(0, 10)
  if (!top.length) return
  const block = `## Kilo Forge: Gelernte Regeln\n${top.map(r => `- ${r.description}`).join("\n")}`
  const kj = await this.readKiloJson()
  kj.instructions = ((kj.instructions ?? "").replace(/## Kilo Forge:[\s\S]*?(?=##|$)/g, "").trim() + "\n\n" + block).trim()
  await this.writeKiloJsonAtomic(kj)
}
```

---

## 9. Schritt 8: SkillMcpDiscovery (Auto-Discovery)

| Aspekt | Entscheidung |
|---|---|
| Auslöser | Nach Prompt-Enter |
| Erkennung | Keyword-Mapping + LLM für Unklares |
| MCP-Quellen | `registry.smithery.ai` (nur verified) + `modelcontextprotocol/servers` |
| Runtime | Node.js + Python |
| Install-Pfad | Global oder Workspace-lokal je nach Typ |
| Update-Check | 1x täglich beim Start |
| Sicherheit | Nur verified Smithery + offizielle modelcontextprotocol org |
| Cleanup | Vorschlag nach 10 Tagen Nichtnutzung |

### Skill-Collections (`~/.kilo-forge/skill-collections.json`)

```json
{
  "collections": [
    { "name": "Kilo Forge Built-in",     "url": "internal://builtin",                                                                            "type": "builtin",      "enabled": true },
    { "name": "Smithery.ai",             "url": "https://registry.smithery.ai/servers",                                                          "type": "smithery-api", "enabled": true },
    { "name": "MCP Official Servers",    "url": "https://raw.githubusercontent.com/modelcontextprotocol/servers/main/README.md",                  "type": "mcp-registry", "enabled": true },
    { "name": "Community Cline Prompts", "url": "https://raw.githubusercontent.com/nickbaumann98/cline_docs/main/prompts/cline-system-prompt.md", "type": "github-raw",   "enabled": true },
    { "name": "Awesome MCP Servers",     "url": "https://raw.githubusercontent.com/punkpeye/awesome-mcp-servers/main/README.md",                  "type": "github-raw",   "enabled": true }
  ]
}
```

### Keyword-Mapping

```typescript
const KEYWORD_CATEGORIES: Record<string, string[]> = {
  "github":      ["github", "git", "repo", "pull request", "issue", "pr"],
  "filesystem":  ["file", "folder", "read", "write", "directory"],
  "browser":     ["web", "browser", "scrape", "crawl", "fetch url"],
  "database":    ["database", "sql", "sqlite", "postgres", "mysql"],
  "docker":      ["docker", "container", "compose"],
  "search":      ["search", "google", "brave"],
  "code-review": ["review", "code quality", "refactor"],
  "testing":     ["test", "unittest", "jest", "vitest", "pytest"],
  "docs":        ["documentation", "readme", "docs"],
}
```

### Smithery API

```typescript
const SMITHERY_API = "https://registry.smithery.ai/servers"

async function searchSmithery(query: string): Promise<SmitheryServer[]> {
  const res = await fetch(`${SMITHERY_API}?q=${encodeURIComponent(query)}&limit=5`)
  const data = await res.json()
  return (data.servers ?? []).filter((s: any) => s.verified === true)
}
```

### Installation in kilo.json

```typescript
// Remote MCP (kein npm install nötig):
kiloJson.mcp[server.qualifiedName] = { type: "remote", url: conn.deploymentUrl, lastUsedAt: now }

// Lokaler MCP (via npx):
kiloJson.mcp[packageName] = { type: "local", command: "npx", args: ["-y", packageName, ...args], lastUsedAt: now }

// Skill (System-Prompt-Snippet):
kiloJson.instructions = ((kiloJson.instructions ?? "") + "\n\n" + skill.content).trim()
```

### Confirm-Dialog

```
┌─────────────────────────────────────────────────────────────────┐
│ Kilo Forge empfiehlt für diesen Task:                           │
│                                                                  │
│ Skills:                                                          │
│ [x] Code Review Skill      "Analysiert Code-Qualität"    [Info] │
│ [x] Testing Skill          "Schreibt Tests automatisch"  [Info] │
│ [ ] Documentation Skill    "Erstellt Doku"               [Info] │
│                                                                  │
│ MCPs:  [Alle MCPs: EIN/AUS]                                      │
│ [x] GitHub MCP (remote)    "Repo-Zugriff, kein Install"  [Info] │
│ [x] Filesystem MCP         "Dateien lesen/schreiben"     [Info] │
│ [ ] Puppeteer MCP          "Browser-Automatisierung"     [Info] │
│                                                                  │
│              [Aktivieren]                   [Ignorieren]        │
└─────────────────────────────────────────────────────────────────┘
```

Dialog verschwindet nach 30 Sekunden automatisch (= Ignorieren).

### Cleanup nach 10 Tagen

```typescript
async function checkUnusedMcps(): Promise<void> {
  const tenDaysAgo = Date.now() - 10 * 24 * 60 * 60 * 1000
  const unused = Object.entries(kiloJson.mcp ?? {})
    .filter(([_, m]) => new Date((m as any).lastUsedAt ?? 0).getTime() < tenDaysAgo)
  if (unused.length > 0) {
    vscode.window.showInformationMessage(
      `${unused.length} MCP(s) wurden 10+ Tage nicht genutzt`,
      "Überprüfen", "Ignorieren"
    ).then(a => { if (a === "Überprüfen") openSettingsSection("mcps") })
  }
}
```

---

## 10. Schritt 9: Account-UI in Settings

Minimale neue Sektionen im bestehenden Settings-Webview (kein Redesign der UI):

```
┌─ Accounts: Anthropic ──────────────────────────┐
│ Strategie: [fill-first v]                      │
│ * Account-1  sk-ant-xxx  aktiv        [X]     │
│   Account-2  sk-ant-yyy              [*][X]   │
│ [+ Konto hinzufügen]                           │
└────────────────────────────────────────────────┘

┌─ Gelernte Regeln ───────────────────────────────┐
│ ***** PowerShell: && -> ;              [X]     │
│ ****  PowerShell: export -> $env:      [X]     │
│ [Alle loeschen]                                │
└────────────────────────────────────────────────┘

┌─ Skills & MCPs ─────────────────────────────────┐
│ Auto-Discovery: [EIN]   MCPs gesamt: [EIN]     │
│ Quellen: [x] Built-in [x] Smithery.ai [+ URL] │
│ GitHub MCP (remote)  heute             [X]    │
│ Filesystem MCP       3 Tagen           [X]    │
└────────────────────────────────────────────────┘
```

Kiro "Konto hinzufügen" zeigt drei Optionen:
- **Auto-Import**: liest `~/.aws/sso/cache/kiro-auth-token.json` (wenn Kiro IDE vorhanden)
- **Device Code Flow**: öffnet Browser, wartet auf Bestätigung
- **API-Key**: direktes Textfeld

---

## 11. Schritt 10: Build & VSIX

```bash
# 1. Bun installieren falls nötig:
bun --version 2>nul || npm install -g bun

# 2. Im Repo-Root:
cd "c:\Users\JahDaGanj\Kilo Forge\Kilo Forge"
bun install

# 3. SDK zuerst bauen (Pflicht!):
bun run --cwd packages/sdk/js build

# 4. Extension bauen (Production):
cd packages/kilo-vscode
bun run package

# 5. VSIX erstellen:
npx @vscode/vsce package --no-dependencies --out kilo-forge.vsix

# 6. In VSCodium installieren:
code --install-extension kilo-forge.vsix
```

### Erwartete Fehler und Loesungen

| Fehler | Ursache | Loesung |
|---|---|---|
| Cannot find module '@kilocode/sdk' | SDK nicht gebaut | `bun run --cwd packages/sdk/js build` zuerst |
| TypeScript-Fehler in neuen Dateien | Inkompatible Types | Interface erweitern oder `as unknown as X` |
| vsce: icon not found | Icon-Pfad falsch | Pfad in package.json pruefen |
| secondarySideBar not found | VSCodium zu alt | VSCodium updaten (min. 1.64) |
| Kiro: profileArn undefined | Kiro IDE nicht installiert | Device Code Flow nutzen |

---

## 12. Bekannte Einschraenkungen

| Einschraenkung | Details |
|---|---|
| Kiro Social Login | Callback `kiro://...` nicht in VSCodium abfangbar. Auto-Import oder Device Code verwenden. |
| Externe Kilo-Links | Backend-Links mit `vscode://kilocode.kilo-code/...` oeffnen nicht in VSCodium. |
| Agnes AI Video | `agnes-video-v2.0` ist async/polling, nicht als Chat-Modell verfuegbar. |
| SSE-Event-Namen | Exakte Namen nach Klonen gegen tatsaechliche Event-Typen verifizieren. |
| kilo.json Format | MCP-Sektion nach Klonen aus opencode-Quellcode verifizieren. |

---

## 13. Anhang: Dateistruktur neuer Dateien

```
packages/kilo-vscode/
├── assets/icons/
│   ├── kilo-forge.svg          <- aus Icons/ kopiert
│   ├── kilo-forge.png          <- aus Icons/ kopiert
│   └── kilo-forge.ico          <- aus Icons/ kopiert
└── src/services/
    ├── AccountManager.ts       <- NEU: Multi-Account
    ├── LearningEngine.ts       <- NEU: Autonomes Lernen
    ├── SkillMcpDiscovery.ts    <- NEU: Auto-Discovery
    ├── kiro/
    │   ├── KiroAutoImport.ts   <- NEU
    │   ├── KiroDeviceCode.ts   <- NEU
    │   └── KiroApiKey.ts       <- NEU
    └── providers/
        ├── AgnesAiProvider.ts  <- NEU
        └── PuterProvider.ts    <- NEU

packages/opencode/src/kilocode/provider/
└── kiro-loader.ts              <- NEU: Effect.ts Custom Loader

~/.kilo-forge/                  (Laufzeit-Daten, nicht im Repo)
├── kilo.json                   <- API-Keys, Provider, MCPs, Instructions
├── accounts.json               <- Multi-Account Metadaten
├── learned-rules.json          <- LearningEngine Regeln
└── skill-collections.json      <- Skill-Quellen URLs
```

---

## Schritt: VisionProxy — Bild-zu-Text-Proxy

Macht text-only Modelle (DeepSeek, Qwen, Mistral usw.) bildverstehend durch automatische Vorverarbeitung vor dem LLM-Aufruf.

### Entscheidungen

| Aspekt | Entscheidung |
|---|---|
| Provider-Reihenfolge | Groq → OpenRouter → Ollama (lokal) |
| Max. Bilder/Nachricht | 3 (konfigurierbar in Settings) |
| Prompt | Kontext-aware (Code/UI/Diagramm/Allgemein) + User-konfigurierbar |
| UI-Hinweis | Kleiner Hinweis "(Bild analysiert via Groq)" |
| Key-Verwaltung | AccountManager (Groq + OpenRouter als neue Provider-Eintraege) |

### Flow

```
User sendet Nachricht mit Bild(ern)
         |
         v
VisionProxy: aktives Modell hat Vision-Support?
  JA  -> direkt senden (kein Proxy noetig)
  NEIN -> weiter
         |
         v
Kontext erkennen aus Prompt-Text:
  "error/fehler/debug" -> code-Prompt
  "ui/screen/layout"   -> ui-Prompt
  "diagram/chart/flow" -> diagram-Prompt
  sonst               -> general-Prompt
         |
         v
Bild(er) -> Groq llama-3.2-11b-vision (30 RPM, kostenlos)
         -> Fallback: OpenRouter gemma-4-31b-it:free
         -> Fallback: Ollama lokal (moondream/llava-phi3/llama3.2-vision)
         -> Fehler: kein Vision-Provider verfuegbar
         |
         v
Original-Nachricht wird ersetzt durch:
  "[Bild 1 Analyse]: Das Bild zeigt TypeScript-Fehler in Zeile 42..."
  "[Bild 2 Analyse]: ..."
  [Original-Text des Users]
         |
         v
Text-only Modell empfaengt alles als normaler Text
```

### Kontext-Prompts

```typescript
// packages/kilo-vscode/src/services/VisionProxy.ts

const VISION_PROMPTS = {
  code:    "Describe this image precisely for a code assistant. Focus on: error messages, code snippets, line numbers, stack traces, variable names. Be exact and technical.",
  ui:      "Describe this UI screenshot for a developer. Focus on: layout, components, buttons, text, colors, interactions, and any visible issues.",
  diagram: "Describe this technical diagram precisely. Focus on: components, connections, labels, arrows, hierarchy, data flow.",
  general: "Describe this image precisely for a developer. Include all text, technical details, and relevant visual information.",
}

// Konfigurierbar in Settings:
// "VisionProxy Beschreibungs-Prompt (leer = automatisch)"
// Wenn gesetzt: ueberschreibt alle obigen Prompts
```

### Vision-Provider API-Aufrufe

```typescript
// Groq (primaer, 30 RPM kostenlos):
POST https://api.groq.com/openai/v1/chat/completions
{ model: "llama-3.2-11b-vision-preview",
  messages: [{ role: "user", content: [
    { type: "image_url", image_url: { url: "data:image/jpeg;base64,..." } },
    { type: "text", text: VISION_PROMPTS[context] }
  ]}], max_tokens: 1024 }

// OpenRouter (Fallback, kostenlos):
POST https://openrouter.ai/api/v1/chat/completions
{ model: "google/gemma-4-31b-it:free", ... }

// Ollama (Offline-Fallback):
POST http://localhost:11434/api/chat
{ model: "moondream", messages: [{ role: "user", content: prompt, images: [base64] }] }
```

### Verfuegbare kostenlose Vision-Provider

| Provider | Modell | Limit | Setup |
|---|---|---|---|
| Groq | llama-3.2-11b-vision-preview | 30 RPM kostenlos | API-Key (console.groq.com) |
| Groq | llama-3.2-90b-vision-preview | 15 RPM kostenlos | Gleicher Key |
| OpenRouter | google/gemma-4-31b-it:free | shared, kostenlos | API-Key (openrouter.ai) |
| Ollama lokal | moondream (1.7 GB) | unbegrenzt | ollama pull moondream |
| Ollama lokal | llava-phi3 (2.9 GB) | unbegrenzt | ollama pull llava-phi3 |
| Ollama lokal | llama3.2-vision (7.9 GB) | unbegrenzt | ollama pull llama3.2-vision |

---

*Kilo Forge Implementierungsplan vollstaendig. Bereit fuer Act Mode.*
