# FRESH CHAT HANDOFF: Leaf-Bloom

## STRICT AI OUTPUT PROTOCOL (FOLLOW EXACTLY)
- NEVER rewrite full files or output `cat << 'EOF'` scripts.
- Reply ONLY with surgical patch blocks in this exact format so `code-atlas --apply .atlas/PATCH.md` can apply them automatically:
```text
FILE: path/to/file.ts
<<<<<<< SEARCH
exact existing lines (include 2 unchanged lines for uniqueness)
=======
updated lines
>>>>>>> REPLACE
```
- To create a new file, leave the SEARCH section empty.

## WORKING TREE STATUS
```text
R  api/gurgaon/history.mjs -> api/gurgaon/[...path].mjs
D  api/gurgaon/index.mjs
D  api/gurgaon/live.mjs
D  api/gurgaon/refresh.mjs
D  gurgaon-archive.mjs
D  scripts/build-gurgaon-seed.py
R  scripts/build-gurgaon-history.py -> scripts/build-history.py
R  scripts/build-gurgaon-seed.mjs -> scripts/build-seed.mjs
D  server.js
R  gurgaon-api.mjs -> server/api.mjs
R  commodities.mjs -> server/commodities.mjs
R  mandi-services.mjs -> server/mandi-client.mjs
R  gurgaon-store.mjs -> server/store.mjs
R  gurgaon-update.mjs -> server/updater.mjs
R  app.js -> src/App.js
R  src/components/Footer.js -> src/components/common/Footer.js
R  src/components/Header.js -> src/components/common/Header.js
R  src/components/Icons.js -> src/components/common/Icons.js
R  src/components/Charts.js -> src/components/detail/Charts.js
R  src/components/Detail.js -> src/components/detail/Detail.js
R  src/components/Hero.js -> src/components/home/Hero.js
R  src/components/LiveBoard.js -> src/components/home/LiveBoard.js
R  src/components/LivePage.js -> src/components/market/LivePage.js
R  src/data.js -> src/services/api.js
R  src/theme.js -> src/theme/index.js
R  src/utils.js -> src/utils/format.js
?? .atlas/
?? atlas/
---
N/A
```

## COMPACT REPO MAP (22 files, 3 links)
- `api/gurgaon/[...path].mjs` (5 lines, javascript)
- `index.js` (4 lines, javascript)
- `metro.config.js` (12 lines, javascript)
- `scripts/build-history.py` (46 lines, python)
- `scripts/build-seed.mjs` (63 lines, javascript)
- `server/api.mjs` (67 lines, javascript)
- `server/commodities.mjs` (21 lines, javascript)
- `server/mandi-client.mjs` (49 lines, javascript)
- `server/store.mjs` (93 lines, javascript)
- `server/updater.mjs` (125 lines, javascript)
- `src/App.js` (74 lines, javascript)
- `src/components/common/Footer.js` (27 lines, javascript)
- `src/components/common/Header.js` (95 lines, javascript)
- `src/components/common/Icons.js` (53 lines, javascript)
- `src/components/detail/Charts.js` (148 lines, javascript)
- `src/components/detail/Detail.js` (176 lines, javascript)
- `src/components/home/Hero.js` (265 lines, javascript)
- `src/components/home/LiveBoard.js` (80 lines, javascript)
- `src/components/market/LivePage.js` (138 lines, javascript)
- `src/services/api.js` (78 lines, javascript)
- `src/theme/index.js` (45 lines, javascript)
- `src/utils/format.js` (30 lines, javascript)

---

# SURGICAL FOCUS SLICE: `src/App.js`
Project: Leaf-Bloom

## 1. TARGET FILE FULL CODE
```javascript
import React, { useCallback, useEffect, useMemo, useRef, useState } from 'react';
import { ScrollView, View, StatusBar, StyleSheet } from 'react-native';
import { colors } from './src/theme';
import { fetchPrices, makeItems } from './src/data';
import Header from './src/components/Header';
import Hero from './src/components/Hero';
import Detail from './src/components/Detail';
import LiveBoard from './src/components/LiveBoard';
import Footer from './src/components/Footer';
import LivePage from './src/components/LivePage';

export default function App() {
  const path = typeof window !== 'undefined' ? window.location.pathname.replace(/\/+$/, '') : '';
  if (path === '/live') return <LivePage />;
  return <Home />;
}

function Home() {
  const [lang, setLang] = useState('en');
  const [selectedId, setSelectedId] = useState(null);
  const [feed, setFeed] = useState({ commodities: [], status: 'Loading Gurgaon prices…' });
  // Re-check the API every 5 minutes so a newly stored price appears on the board without a page reload.
  useEffect(() => {
    let controller;
    const load = () => {
      controller?.abort();
      controller = new AbortController();
      const { signal } = controller;
      fetchPrices('/api/gurgaon', signal).then(body => {
        setFeed({ commodities: body.commodities, status: body.error ? 'Could not check for newer prices' : '', checkedAt: body.checkedAt });
      }).catch(error => {
        if (!signal.aborted) setFeed(prev => (prev.commodities.length ? { ...prev, status: 'Could not refresh prices' } : { commodities: [], status: error.message }));
      });
    };
    load();
    const timer = setInterval(load, 5 * 60 * 1000);
    return () => { clearInterval(timer); controller?.abort(); };
  }, []);
  const items = useMemo(() => makeItems(feed.commodities), [feed.commodities]);
  const scroller = useRef(null);
  const detailY = useRef(0);

  const select = useCallback((id) => {
    setSelectedId(id);
    // wait for the detail section to lay out, then bring it into view
    setTimeout(() => scroller.current && scroller.current.scrollTo({ y: Math.max(detailY.current - 96, 0), animated: true }), 80);
  }, []);

  const home = useCallback(() => {
    setSelectedId(null);
    scroller.current && scroller.current.scrollTo({ y: 0, animated: true });
  }, []);

  const item = items.find(quote => quote.id === selectedId);

  return (
    <View style={styles.root}>
      <StatusBar barStyle="light-content" />
      <ScrollView ref={scroller} stickyHeaderIndices={[0]} contentContainerStyle={{ backgroundColor: colors.page }} keyboardShouldPersistTaps="handled">
        <Header items={items} onSelect={select} onHome={home} />
        <Hero items={items} lang={lang} setLang={setLang} onSelect={select} selectedId={selectedId} />
        {item && (
          <View onLayout={(e) => (detailY.current = e.nativeEvent.layout.y)}>
            <Detail key={item.id} item={item} lang={lang} onClose={home} />
          </View>
        )}
        <LiveBoard items={items} feed={feed} lang={lang} onSelect={select} selectedId={selectedId} />
        <Footer />
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({ root: { flex: 1, backgroundColor: colors.page } });

```

## 2. UPSTREAM DEPENDENCIES (Contracts Only)

## 3. DIRECT CALLERS (Must Not Break)

## 4. FULL TRANSITIVE BLAST RADIUS (0 files)
