# CODEBASE ATLAS: Leaf-Bloom
Files Indexed: 30 | Internal Dependency Links: 53

## Recent Git Activity
```text
11734db first commit
aa9dc42 Update Leaf-Bloom mandi pipeline, source status, and 320px UI fixes
652d403 mic fix
c8ca17b header fix
167899f server fix
```

## Core Hub Files (High Impact - Edit Carefully)
- `src/theme/index.js` — imported by **9** files
- `server/commodities.mjs` — imported by **7** files
- `src/utils/format.js` — imported by **5** files
- `src/components/common/Icons.js` — imported by **4** files
- `server/mandi-client.mjs` — imported by **3** files
- `src/context/AuthContext.js` — imported by **3** files
- `src/services/api.js` — imported by **3** files
- `src/utils/translate.js` — imported by **3** files
- `server/api.mjs` — imported by **2** files
- `server/store.mjs` — imported by **2** files

## Module Map & AST Contracts
### `api/gurgaon/[...path].mjs` (5 lines)
- **Depends on:** `server/api.mjs`
- **Used by:** None
- **AST Symbols:**
  - `L3: function handler(req, res) {`

### `index.js` (4 lines)
- **Depends on:** `src/App.js`
- **Used by:** None
- **AST Symbols:**
  - None

### `metro.config.js` (12 lines)
- **Depends on:** `server/api.mjs`
- **Used by:** None
- **AST Symbols:**
  - None

### `scripts/build-history.py` (46 lines)
- **Depends on:** None
- **Used by:** None
- **AST Symbols:**
  - `L31: def num(v):`

### `scripts/build-seed.mjs` (63 lines)
- **Depends on:** `server/commodities.mjs`
- **Used by:** None
- **AST Symbols:**
  - `L15: function parseCsv(text) {`
  - `L33: const h = rows.findIndex(r => r[0] === 'State/UT')`
  - `L45: const existing = entry.records.find(x => x[0] === date)`
  - `L53: function r0(row) { return row.slice(0, 5).join('|'); }`
  - `L55: const dates = Object.values(district).flatMap(v => v.records.map(x => x[0])).sort()`

### `scripts/import-mandi-csv.mjs` (187 lines)
- **Depends on:** `server/commodities.mjs`
- **Used by:** None
- **AST Symbols:**
  - `L5: function loadDotEnv() {`
  - `L20: function splitCsvLine(line) {`
  - `L44: function toIsoDate(val) {`
  - `L52: function parseCsvFile(filePath) {`
  - `L53: const lines = readFileSync(filePath, 'utf8').split(/\r?\n/).map(l => l.trim()).filter(Boolean)`
  - `L72: const idxArrival = headers.findIndex(h => h.toLowerCase().startsWith('arrival quantity'))`
  - `L73: const idxModal = headers.findIndex(h => h.toLowerCase().startsWith('modal price'))`
  - `L109: function collectCsvFiles(targetPath) {`
  - `L123: async function upsertBatch(url, key, batch) {`
  - `L137: const text = await res.text().catch(() => '')`
  - `L142: async function main() {`

### `scripts/import-mandi-json.mjs` (169 lines)
- **Depends on:** `server/commodities.mjs`
- **Used by:** None
- **AST Symbols:**
  - `L4: function loadDotEnv() {`
  - `L19: function extractRowsFromJson(filePath) {`
  - `L108: async function upsertBatch(url, key, batch) {`
  - `L122: const text = await res.text().catch(() => '')`
  - `L127: async function main() {`

### `scripts/sync-api-to-supabase.mjs` (116 lines)
- **Depends on:** `server/commodities.mjs`, `server/mandi-client.mjs`, `server/updater.mjs`
- **Used by:** None
- **AST Symbols:**
  - `L6: function loadDotEnv() {`
  - `L21: function buildRowsFromApi(records, today) {`
  - `L66: async function upsertBatch(url, key, batch) {`
  - `L80: const text = await res.text().catch(() => '')`
  - `L85: async function main() {`

### `server/api.mjs` (76 lines)
- **Depends on:** `server/commodities.mjs`, `server/mandi-client.mjs`, `server/store.mjs`, `server/updater.mjs`
- **Used by:** `api/gurgaon/[...path].mjs`, `metro.config.js`
- **AST Symbols:**
  - `L6: function send(res, status, body, cache = 'no-store') {`
  - `L12: function toResponse(doc, status) {`
  - `L13: const commodities = Object.entries(doc.district).map(([key, entry]) => ({`
  - `L19: const hasDataGov = commodities.some(c => c.series.some(s => s.source === 'data.gov.in'))`
  - `L34: async function gurgaonApi(req, res) {`
  - `L48: const perKg = v => { const n = validPrice(v); return n === null ? null : n / 100; }`
  - `L50: const rows = records.filter(isGurgaon).map(r => ({`
  - `L70: const [doc, status] = await Promise.all([loadDistrict(), loadStatus().catch(() => ({}))])`

### `server/auth.mjs` (0 lines)
- **Depends on:** None
- **Used by:** None
- **AST Symbols:**
  - None

### `server/commodities.mjs` (21 lines)
- **Depends on:** None
- **Used by:** `scripts/build-seed.mjs`, `scripts/import-mandi-csv.mjs`, `scripts/import-mandi-json.mjs`, `scripts/sync-api-to-supabase.mjs`, `server/api.mjs`, `server/store.mjs`, `server/updater.mjs`
- **AST Symbols:**
  - `L2: function normalizeCommodity(value) {`
  - `L15: export const normalizeMarket = value => String(value || '').trim().toLowerCase().replace(/\s+/g, ' ');`
  - `L18: export const DISPLAY_NAMES = {`

### `server/mandi-client.mjs` (67 lines)
- **Depends on:** None
- **Used by:** `scripts/sync-api-to-supabase.mjs`, `server/api.mjs`, `server/updater.mjs`
- **AST Symbols:**
  - `L7: function readEnvKey(name) {`
  - `L22: function apiErrorMessage(body, source, status) {`
  - `L27: async function getJson(url, options, source) {`
  - `L43: async function fetchDataGov({ state, district }) {`

### `server/store.mjs` (215 lines)
- **Depends on:** `server/commodities.mjs`
- **Used by:** `server/api.mjs`, `server/updater.mjs`
- **AST Symbols:**
  - `L14: const kvUrl = () => process.env.KV_REST_API_URL || process.env.UPSTASH_REDIS_REST_URL`
  - `L15: const kvToken = () => process.env.KV_REST_API_TOKEN || process.env.UPSTASH_REDIS_REST_TOKEN`
  - `L17: function backend() {`
  - `L21: export const isPersistent = () => backend() !== 'none';`
  - `L23: async function redis(command) {`
  - `L28: const body = await response.json().catch(() => ({}))`
  - `L34: function loadSeed() {`
  - `L43: async function read(name) {`
  - `L55: async function write(name, value) {`
  - `L71: function mergeSeed(stored, seed) {`
  - `L76: const byDate = new Map(entry.records.map(r => [r[0], r]))`
  - `L86: function supabaseConfig() {`
  - `L95: async function loadFromSupabase() {`
  - `L110: const errText = await res.text().catch(() => '')`
  - `L178: const dateMap = new Map(existing.records.map(rec => [rec[0], rec]))`
  - `L191: function getDistrictSource() {`
  - `L195: async function loadDistrict() {`
  - `L196: const fromSb = await loadFromSupabase().catch(() => null)`
  - `L211: export const saveDistrict = doc => write('district', doc);`
  - `L212: export const loadMarket = async key => (await read('market:' + key)) || null;`
  - `L213: export const saveMarket = (key, doc) => write('market:' + key, doc);`
  - `L214: export const loadStatus = async () => (await read('status')) || {};`
  - `L215: export const saveStatus = doc => write('status', doc);`

### `server/updater.mjs` (125 lines)
- **Depends on:** `server/commodities.mjs`, `server/mandi-client.mjs`, `server/store.mjs`
- **Used by:** `scripts/sync-api-to-supabase.mjs`, `server/api.mjs`
- **AST Symbols:**
  - `L5: export const LOCATION = { state: 'Haryana', district: 'Gurgaon', markets: [] };`
  - `L8: function indiaToday(now = new Date()) {`
  - `L13: function validPrice(value) {`
  - `L19: export const fromDataGovDate = value => {`
  - `L24: export const isGurgaon = r => String(r.state).trim().toLowerCase() === 'haryana'`
  - `L29: function groupApiRows(rows, today) {`
  - `L51: function applyDistrictUpdates(district, grouped) {`
  - `L63: const mean = prices.reduce((a, b) => a + b, 0) / prices.length`
  - `L72: function applyMarketUpdates(existing, market, grouped) {`
  - `L79: const have = new Set(series.map(r => r[0]))`
  - `L88: async function refreshPrices({ force = false, minIntervalMs = 30 * 60 * 1000 } = {}) {`
  - `L89: const status = await loadStatus().catch(() => ({}))`
  - `L110: const subset = Object.fromEntries(Object.entries(grouped).filter(([k]) => known.has(k)))`

### `src/App.js` (103 lines)
- **Depends on:** `src/components/auth/AuthModal.js`, `src/components/common/Footer.js`, `src/components/common/Header.js`, `src/components/detail/Detail.js`, `src/components/home/Hero.js`, `src/components/home/LiveBoard.js`, `src/components/market/LivePage.js`, `src/context/AuthContext.js`, `src/services/api.js`, `src/theme/index.js`, `src/utils/translate.js`
- **Used by:** `index.js`
- **AST Symbols:**
  - `L15: function App() {`
  - `L24: function Home() {`
  - `L34: const changeLang = useCallback((nextLang) => {`
  - `L42: const load = () => {`
  - `L67: const items = useMemo(() => makeItems(feed.commodities), [feed.commodities])`
  - `L71: const select = useCallback((id) => {`
  - `L77: const home = useCallback(() => {`
  - `L82: const item = items.find(quote => quote.id === selectedId)`

### `src/components/auth/AuthModal.js` (388 lines)
- **Depends on:** `src/components/common/Icons.js`, `src/context/AuthContext.js`, `src/theme/index.js`
- **Used by:** `src/App.js`
- **AST Symbols:**
  - `L8: function EyeToggle({ shown, onPress }) {`
  - `L30: function RoleCheckbox({ label, desc, checked, onPress }) {`
  - `L48: function AuthModal({ visible, onClose }) {`
  - `L64: const reset = (nextMode) => {`
  - `L72: const submit = async () => {`

### `src/components/common/Footer.js` (65 lines)
- **Depends on:** `src/theme/index.js`, `src/utils/translate.js`
- **Used by:** `src/App.js`
- **AST Symbols:**
  - `L8: function Footer() {`

### `src/components/common/Header.js` (210 lines)
- **Depends on:** `src/components/common/Icons.js`, `src/context/AuthContext.js`, `src/theme/index.js`, `src/utils/format.js`, `src/utils/translate.js`
- **Used by:** `src/App.js`
- **AST Symbols:**
  - `L11: function Ticker({ items, onSelect }) {`
  - `L25: const row = (key, measure) => (`
  - `L56: function Header({ items, feed, lang, setLang, onSelect, onHome, onOpenAuth }) {`

### `src/components/common/Icons.js` (60 lines)
- **Depends on:** None
- **Used by:** `src/components/auth/AuthModal.js`, `src/components/common/Header.js`, `src/components/detail/Detail.js`, `src/components/home/Hero.js`
- **AST Symbols:**
  - `L4: const base = (size, color, sw = 2) => ({`
  - `L9: export const SearchIcon = ({ size = 20, color = '#6C7A63' }) => (`
  - `L16: export const MicIcon = ({ size = 20, color = '#fff' }) => (`
  - `L24: export const CloseIcon = ({ size = 18, color = '#6C7A63' }) => (`
  - `L31: export const ArrowLeftIcon = ({ size = 18, color = '#0C4C00' }) => (`
  - `L38: export const UserIcon = ({ size = 18, color = '#0C4C00' }) => (`
  - `L46: export const LeafShape = ({ size = 220, color = '#fff', opacity = 0.06, style }) => (`
  - `L53: export const BloomShape = ({ size = 160, color = '#F0577B', opacity = 0.14, style }) => (`

### `src/components/detail/Charts.js` (148 lines)
- **Depends on:** `src/theme/index.js`, `src/utils/format.js`
- **Used by:** `src/components/detail/Detail.js`
- **AST Symbols:**
  - `L9: function PriceChart({ data, symbol, unit, height = 240 }) {`
  - `L13: const g = useMemo(() => {`
  - `L14: const lo = Math.min(...data.map((d) => d.low ?? d.modal))`
  - `L15: const hi = Math.max(...data.map((d) => d.high ?? d.modal))`
  - `L25: const tx = (t) => PAD.l + (t1 === t0 ? iw / 2 : ((t - t0) / (t1 - t0)) * iw)`
  - `L26: const x = (i) => tx(data[i].date.getTime())`
  - `L27: const y = (v) => PAD.t + ih - ((v - g.yMin) / (g.yMax - g.yMin || 1)) * ih`
  - `L29: const line = data.map((d, i) => (i === 0 ? `M${x(0).toFixed(1)} ${y(d.modal).toFixed(1)}``
  - `L35: const xl = Array.from({ length: nx }, (_, k) => (nx === 1 ? t0 : t0 + (k / (nx - 1)) * (t1 - t0)))`
  - `L37: const locate = (e) => {`
  - `L91: function MonthlyBars({ months, symbol, height = 230 }) {`
  - `L94: const maxV = Math.max(...months.map((m) => m.avg))`
  - `L100: const y = (v) => PAD.t + ih - (v / yMax) * ih`

### `src/components/detail/Detail.js` (182 lines)
- **Depends on:** `src/components/common/Icons.js`, `src/components/detail/Charts.js`, `src/services/api.js`, `src/theme/index.js`, `src/utils/format.js`
- **Used by:** `src/App.js`
- **AST Symbols:**
  - `L9: const Stat = ({ label, value, tone }) => (`
  - `L16: const Card = ({ children, style }) => <View style={[styles.card, style]}>{children}</View>`
  - `L18: function Detail({ item, lang, onClose }) {`
  - `L22: const r = RANGES.find(x => x.key === range)`
  - `L23: const days = useMemo(() => observations(item, r.days), [item, r.days])`
  - `L24: const months = useMemo(() => monthlyAverages(days), [days])`
  - `L25: const modals = days.map(d => d.modal)`
  - `L28: const avg = days.length ? modals.reduce((sum, v) => sum + v, 0) / days.length : null`

### `src/components/home/Hero.js` (325 lines)
- **Depends on:** `src/components/common/Icons.js`, `src/theme/index.js`
- **Used by:** `src/App.js`
- **AST Symbols:**
  - `L7: function Highlight({ text, q, style, hlStyle }) {`
  - `L19: function Hero({ items, lang, onSelect, selectedId }) {`
  - `L36: const toggleVoice = () => {`
  - `L84: const results = useMemo(() => {`
  - `L106: const pick = (it) => {`
  - `L113: const onKey = (e) => {`
  - `L121: const marketHighlights = useMemo(() => {`

### `src/components/home/LiveBoard.js` (315 lines)
- **Depends on:** `src/theme/index.js`, `src/utils/format.js`
- **Used by:** `src/App.js`
- **AST Symbols:**
  - `L6: export const useCols = () => {`
  - `L38: function PriceCard({ item, lang, onPress, active, unitMode }) {`
  - `L91: function LiveBoard({ items, feed, lang, onSelect, selectedId }) {`
  - `L98: const sections = useMemo(() => {`
  - `L108: const sorter = (a, b) => {`
  - `L123: const counts = useMemo(() => ({`

### `src/components/market/LivePage.js` (138 lines)
- **Depends on:** `src/services/api.js`, `src/theme/index.js`, `src/utils/format.js`
- **Used by:** `src/App.js`
- **AST Symbols:**
  - `L12: function LivePage() {`
  - `L19: const load = () => {`
  - `L32: const markets = useMemo(() => ['All', ...[...new Set((feed.rows || []).map(r => r.market))].sort()], [feed.rows])`
  - `L33: const rows = useMemo(() => (feed.rows || [])`
  - `L37: const newest = feed.rows?.length ? feed.rows.reduce((m, r) => (r.date > m ? r.date : m), '') : null`

### `src/context/AuthContext.js` (70 lines)
- **Depends on:** `src/lib/supabase.js`
- **Used by:** `src/App.js`, `src/components/auth/AuthModal.js`, `src/components/common/Header.js`
- **AST Symbols:**
  - `L14: function AuthProvider({ children }) {`
  - `L27: const { data: listener } = supabase.auth.onAuthStateChange((_event, session) => {`
  - `L33: const signIn = async (email, password, rememberMe = true) => {`
  - `L40: const resetPassword = async (email) => {`
  - `L47: const signUp = async (email, password, fullName, role = 'consumer') => {`
  - `L58: const signOut = async () => {`
  - `L70: export const useAuth = () => useContext(AuthContext);`

### `src/lib/supabase.js` (58 lines)
- **Depends on:** None
- **Used by:** `src/context/AuthContext.js`
- **AST Symbols:**
  - `L6: export const isSupabaseConfigured = Boolean(`
  - `L12: function setRememberPreference(remember) {`
  - `L50: export const supabase = isSupabaseConfigured`

### `src/services/api.js` (80 lines)
- **Depends on:** None
- **Used by:** `src/App.js`, `src/components/detail/Detail.js`, `src/components/market/LivePage.js`
- **AST Symbols:**
  - `L21: export const RANGES = [{ key: '7D', days: 7 }, { key: '30D', days: 30 }, { key: '90D', days: 90 }, { key: '6M', days: 180 }];`
  - `L23: async function fetchPrices(path, signal) {`
  - `L33: const parseDay = (iso) => new Date(iso + 'T12:00:00')`
  - `L36: function makeItems(commodities = []) {`
  - `L39: const series = (c.series || []).filter(r => Number.isFinite(r.modal) && r.modal > 0 && r.date)`
  - `L55: function observations(item, days) {`
  - `L70: function monthlyAverages(days) {`

### `src/theme/index.js` (45 lines)
- **Depends on:** None
- **Used by:** `src/App.js`, `src/components/auth/AuthModal.js`, `src/components/common/Footer.js`, `src/components/common/Header.js`, `src/components/detail/Charts.js`, `src/components/detail/Detail.js`, `src/components/home/Hero.js`, `src/components/home/LiveBoard.js`, `src/components/market/LivePage.js`
- **AST Symbols:**
  - `L2: export const colors = {`
  - `L35: export const font = {`
  - `L39: export const shadow = {`
  - `L45: export const MAX_W = 1180;`

### `src/utils/format.js` (30 lines)
- **Depends on:** None
- **Used by:** `src/components/common/Header.js`, `src/components/detail/Charts.js`, `src/components/detail/Detail.js`, `src/components/home/LiveBoard.js`, `src/components/market/LivePage.js`
- **AST Symbols:**
  - `L1: export const amount = (n, symbol = '') => Number.isFinite(n) ? symbol + n.toFixed(2) : '—';`
  - `L3: export const pct = (n, signed = true) => (signed && n > 0 ? '+' : '') + n.toFixed(2) + '%';`
  - `L5: const pad = (n) => String(n).padStart(2, '0')`
  - `L6: export const isoDate = (d) => `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;`
  - `L7: export const mmdd = (d) => `${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;`
  - `L9: export const dayMon = (d) => `${d.getDate()} ${MON[d.getMonth()]}`;`
  - `L10: export const monYY = (d) => `${MON[d.getMonth()]} ${String(d.getFullYear()).slice(2)}`;`
  - `L11: export const clock = (d) => {`
  - `L19: function niceTicks(min, max, count = 6) {`

### `src/utils/translate.js` (99 lines)
- **Depends on:** None
- **Used by:** `src/App.js`, `src/components/common/Footer.js`, `src/components/common/Header.js`
- **AST Symbols:**
  - `L4: function getSavedWebLanguage() {`
  - `L10: function initWebTranslate() {`
  - `L66: function setCookie(val) {`
  - `L74: function setWebLanguage(lang) {`
  - `L79: const applyToCombo = (tries = 0) => {`
  - `L94: function noTranslateRef(node) {`







git branch -M main
git remote add origin https://github.com/jagguCoder/Leaf-Bloom
