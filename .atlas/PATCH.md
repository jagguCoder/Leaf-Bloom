FILE: src/components/common/Icons.js
<<<<<<< SEARCH
export const ArrowLeftIcon = ({ size = 18, color = '#0C4C00' }) => (
  <Svg {...base(size, color)}>
    <Line x1="19" y1="12" x2="5" y2="12" />
    <Path d="M12 19l-7-7 7-7" />
  </Svg>
);
=======
export const ArrowLeftIcon = ({ size = 18, color = '#0C4C00' }) => (
  <Svg {...base(size, color)}>
    <Line x1="19" y1="12" x2="5" y2="12" />
    <Path d="M12 19l-7-7 7-7" />
  </Svg>
);

export const UserIcon = ({ size = 18, color = '#0C4C00' }) => (
  <Svg {...base(size, color)}>
    <Path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2" />
    <Circle cx="12" cy="7" r="4" />
  </Svg>
);
>>>>>>> REPLACE

FILE: src/components/common/Header.js
<<<<<<< SEARCH
import { useAuth } from '../../context/AuthContext';
import { noTranslateRef } from '../../utils/translate';

const logoMark = require('../../../assets/logo-mark.png');
=======
import { useAuth } from '../../context/AuthContext';
import { noTranslateRef } from '../../utils/translate';
import { UserIcon } from './Icons';

const logoFull = require('../../../assets/logo-full.png');
>>>>>>> REPLACE

FILE: src/components/common/Header.js
<<<<<<< SEARCH
        <View style={[styles.inner, small && { paddingHorizontal: 8, paddingVertical: 8, gap: 5 }]}>
          <Pressable onPress={onHome} style={[styles.brand, small && { gap: 6 }]} accessibilityRole="link">
            <View style={styles.badge}>
              <Image source={logoMark} style={[styles.badgeImg, small && { width: 42, height: 18 }]} resizeMode="contain" />
            </View>
            <View>
              <Text ref={noTranslateRef} style={[styles.brandText, small && { fontSize: 16 }]} numberOfLines={1}>
                Leaf <Text style={{ color: colors.pinkOnDark }}>&amp;</Text> Bloom
              </Text>
              {!small && <Text style={styles.brandSub}>GURGAON MANDI BOARD</Text>}
            </View>
          </Pressable>

          <View style={[styles.actions, small && { gap: 4, flexShrink: 1 }]}>
            <Pressable style={[styles.livePill, small && { paddingHorizontal: 7, paddingVertical: 5, gap: 4 }]} onPress={() => window.location.assign('/live')} accessibilityRole="link">
              <View style={[styles.liveDot, dotStyle]} />
              <Text style={[styles.liveText, small && { fontSize: 11 }]} numberOfLines={1}>{small ? 'Live' : 'Mandi Table'}</Text>
            </Pressable>

            {user ? (
              <View style={styles.userGroup}>
                {!small && role && (
                  <View style={[styles.roleBadge, role === 'merchant' && styles.roleBadgeMerchant]}>
                    <Text style={styles.roleBadgeTxt}>{role.toUpperCase()}</Text>
                  </View>
                )}
                <Pressable style={styles.authBtn} onPress={signOut}>
                  <Text style={styles.authBtnText} numberOfLines={1}>
                    {small ? 'Logout' : `${user.email.split('@')[0]} · Logout`}
                  </Text>
                </Pressable>
              </View>
            ) : (
              <Pressable style={[styles.loginBtn, small && { paddingHorizontal: 7, paddingVertical: 5 }]} onPress={onOpenAuth}>
                <Text style={[styles.loginBtnText, small && { fontSize: 11 }]} numberOfLines={1}>{small ? 'Login' : 'Login / Sign up'}</Text>
              </Pressable>
            )}

            <View ref={noTranslateRef} style={[styles.langToggle, small && { padding: 2 }]}>
              {[['en', 'EN'], ['hi', 'हि']].map(([k, label]) => (
                <Pressable key={k} onPress={() => setLang(k)} style={[styles.langBtn, lang === k && styles.langOn]}>
                  <Text style={[styles.langTxt, lang === k && styles.langTxtOn]}>{label}</Text>
                </Pressable>
              ))}
            </View>
          </View>
        </View>
=======
        <View style={[styles.inner, small && { paddingHorizontal: 10, paddingVertical: 8, gap: 8 }]}>
          <Pressable onPress={onHome} style={[styles.brand, small && { gap: 8 }]} accessibilityRole="link">
            <View style={[styles.badge, small && styles.badgeSmall]}>
              <Image source={logoFull} style={[styles.badgeImg, small && styles.badgeImgSmall]} resizeMode="contain" />
            </View>
            <View style={{ flexShrink: 1, minWidth: 0 }}>
              <Text ref={noTranslateRef} style={[styles.brandText, small && { fontSize: 15.5 }]} numberOfLines={1}>
                Leaf <Text style={{ color: colors.pinkOnDark }}>&amp;</Text> Bloom
              </Text>
              {!small && <Text style={styles.brandSub}>GURGAON MANDI BOARD</Text>}
            </View>
          </Pressable>

          <View style={[styles.actions, small && { gap: 6 }]}>
            {!small && (
              <Pressable style={styles.livePill} onPress={() => window.location.assign('/live')} accessibilityRole="link">
                <View style={[styles.liveDot, dotStyle]} />
                <Text style={styles.liveText} numberOfLines={1}>Mandi Table</Text>
              </Pressable>
            )}

            {user ? (
              <View style={styles.userGroup}>
                {!small && role && (
                  <View style={[styles.roleBadge, role === 'merchant' && styles.roleBadgeMerchant]}>
                    <Text style={styles.roleBadgeTxt}>{role.toUpperCase()}</Text>
                  </View>
                )}
                <Pressable
                  style={[styles.authBtn, small && { paddingHorizontal: 9, paddingVertical: 6 }]}
                  onPress={signOut}
                  accessibilityRole="button"
                  accessibilityLabel="Logout"
                >
                  <UserIcon size={15} color="#fff" />
                  <Text style={[styles.authBtnText, small && { fontSize: 11 }]} numberOfLines={1}>
                    {small ? 'Logout' : `${user.email.split('@')[0]} · Logout`}
                  </Text>
                </Pressable>
              </View>
            ) : (
              <Pressable
                style={[styles.userIconBtn, small && styles.userIconBtnSmall]}
                onPress={onOpenAuth}
                accessibilityRole="button"
                accessibilityLabel="Login or Sign up"
              >
                <UserIcon size={small ? 17 : 18} color={colors.forest800} />
              </Pressable>
            )}

            <View ref={noTranslateRef} style={[styles.langToggle, small && { padding: 2 }]}>
              {[['en', 'EN'], ['hi', 'हि']].map(([k, label]) => (
                <Pressable
                  key={k}
                  onPress={() => setLang(k)}
                  style={[styles.langBtn, small && { paddingHorizontal: 7, paddingVertical: 4 }, lang === k && styles.langOn]}
                >
                  <Text style={[styles.langTxt, small && { fontSize: 11 }, lang === k && styles.langTxtOn]}>{label}</Text>
                </Pressable>
              ))}
            </View>
          </View>
        </View>
>>>>>>> REPLACE

FILE: src/components/common/Header.js
<<<<<<< SEARCH
  brand: { flexDirection: 'row', alignItems: 'center', gap: 11, flexShrink: 1, minWidth: 0, maxWidth: '100%' },
  badge: {
    width: 64, height: 38, borderRadius: 11, backgroundColor: colors.cream, alignItems: 'center',
    justifyContent: 'center', overflow: 'hidden', boxShadow: '0 2px 10px rgba(0,0,0,0.28)',
    borderWidth: 1, borderColor: 'rgba(255,255,255,0.4)',
  },
  badgeImg: { width: 58, maxWidth: '100%', height: 22, resizeMode: 'contain' },
  brandText: { color: '#fff', fontSize: 19, fontWeight: '800', letterSpacing: -0.3, fontFamily: font.family },
  brandSub: { color: colors.mintOnDark, fontSize: 9.5, fontWeight: '700', letterSpacing: 1.4, marginTop: 1, fontFamily: font.family },
  actions: { flexDirection: 'row', alignItems: 'center', gap: 10, flexShrink: 1, flexWrap: 'wrap', justifyContent: 'flex-end', maxWidth: '100%' },
=======
  brand: { flexDirection: 'row', alignItems: 'center', gap: 10, flexShrink: 1, minWidth: 0 },
  badge: {
    width: 44, height: 44, borderRadius: 12, backgroundColor: colors.cream, alignItems: 'center',
    justifyContent: 'center', padding: 3, overflow: 'hidden', boxShadow: '0 2px 10px rgba(0,0,0,0.28)',
    borderWidth: 1, borderColor: 'rgba(255,255,255,0.4)', flexShrink: 0,
  },
  badgeSmall: { width: 36, height: 36, borderRadius: 10, padding: 2 },
  badgeImg: { width: 38, height: 38, resizeMode: 'contain' },
  badgeImgSmall: { width: 32, height: 32 },
  brandText: { color: '#fff', fontSize: 19, fontWeight: '800', letterSpacing: -0.3, fontFamily: font.family },
  brandSub: { color: colors.mintOnDark, fontSize: 9.5, fontWeight: '700', letterSpacing: 1.4, marginTop: 1, fontFamily: font.family },
  actions: { flexDirection: 'row', alignItems: 'center', gap: 10, flexShrink: 0 },
>>>>>>> REPLACE

FILE: src/components/common/Header.js
<<<<<<< SEARCH
  authBtn: {
    backgroundColor: 'rgba(255,255,255,0.14)', paddingHorizontal: 12, paddingVertical: 7,
    borderRadius: 20, borderWidth: 1, borderColor: 'rgba(255,255,255,0.24)',
  },
  authBtnText: { color: '#fff', fontSize: 12.5, fontWeight: '700', fontFamily: font.family },
  loginBtn: {
    backgroundColor: colors.cream, paddingHorizontal: 14, paddingVertical: 7,
    borderRadius: 20, boxShadow: '0 2px 8px rgba(0,0,0,0.2)',
  },
  loginBtnText: { color: colors.forest800, fontSize: 12.5, fontWeight: '800', fontFamily: font.family },
=======
  authBtn: {
    flexDirection: 'row', alignItems: 'center', gap: 6,
    backgroundColor: 'rgba(255,255,255,0.14)', paddingHorizontal: 12, paddingVertical: 7,
    borderRadius: 20, borderWidth: 1, borderColor: 'rgba(255,255,255,0.24)',
  },
  authBtnText: { color: '#fff', fontSize: 12.5, fontWeight: '700', fontFamily: font.family },
  userIconBtn: {
    width: 36, height: 36, borderRadius: 18, backgroundColor: colors.cream,
    alignItems: 'center', justifyContent: 'center',
    boxShadow: '0 2px 8px rgba(0,0,0,0.2)',
  },
  userIconBtnSmall: { width: 34, height: 34, borderRadius: 17 },
>>>>>>> REPLACE

FILE: src/components/home/LiveBoard.js
<<<<<<< SEARCH
  controlsGroup: {
    flexDirection: 'row', flexWrap: 'wrap', alignItems: 'center', gap: 6, maxWidth: '100%',
  },
  segmented: {
    flexDirection: 'row', flexWrap: 'wrap', alignItems: 'center', gap: 3, padding: 2, borderRadius: 10,
    backgroundColor: colors.cream, borderWidth: 1, borderColor: colors.line, maxWidth: '100%',
  },
  segBtn: { paddingHorizontal: 7, paddingVertical: 4, borderRadius: 8 },
  segTxt: { fontSize: 10.5, fontWeight: '700', color: colors.forest800, fontFamily: font.family },
  segBtnOn: { backgroundColor: colors.forest800 },
  segTxt: { fontSize: 12, fontWeight: '700', color: colors.muted, fontFamily: font.family },
  segTxtOn: { color: '#fff' },

  toolbarRow: {
    flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between', flexWrap: 'wrap',
    gap: 10, marginBottom: 14, paddingHorizontal: 4,
  },

  filterRow: {
    flexDirection: 'row', flexWrap: 'wrap', backgroundColor: colors.cream, borderRadius: 12, padding: 4,
    borderWidth: 1, borderColor: colors.line, gap: 4,
  },
  filterBtn: { paddingHorizontal: 12, paddingVertical: 7, borderRadius: 9 },
  filterBtnOn: { backgroundColor: colors.forest800 },
  filterTxt: { fontSize: 12, fontWeight: '700', color: colors.muted, fontFamily: font.family },
  filterTxtOn: { color: '#fff' },
=======
  controlsGroup: {
    flexDirection: 'row', flexWrap: 'wrap', alignItems: 'center', gap: 8, maxWidth: '100%', flexShrink: 1,
  },
  segmented: {
    flexDirection: 'row', flexWrap: 'wrap', alignItems: 'center', gap: 2, padding: 3, borderRadius: 10,
    backgroundColor: colors.cream, borderWidth: 1, borderColor: colors.line, maxWidth: '100%',
  },
  segBtn: { paddingHorizontal: 9, paddingVertical: 5, borderRadius: 7 },
  segBtnOn: { backgroundColor: colors.forest800 },
  segTxt: { fontSize: 11.5, fontWeight: '700', color: colors.muted, fontFamily: font.family },
  segTxtOn: { color: '#fff' },

  toolbarRow: {
    width: '100%', maxWidth: '100%', marginBottom: 14, paddingHorizontal: 2,
  },

  filterRow: {
    flexDirection: 'row', flexWrap: 'wrap', alignItems: 'center', width: '100%', maxWidth: '100%', gap: 6,
  },
  filterBtn: {
    paddingHorizontal: 12, paddingVertical: 7, borderRadius: 999,
    backgroundColor: colors.cream, borderWidth: 1, borderColor: colors.line,
  },
  filterBtnOn: {
    backgroundColor: colors.forest800, borderColor: colors.forest800,
    boxShadow: '0 2px 6px rgba(12,76,0,0.2)',
  },
  filterTxt: { fontSize: 12, fontWeight: '700', color: colors.forest800, fontFamily: font.family },
  filterTxtOn: { color: '#fff' },
>>>>>>> REPLACE
