# AUDIO FEATURES REFINEMENT - UPDATE SUMMARY
## Realistic Offline Constraints Applied

**Last Updated:** 2026-02-09  
**Status:** ⚠️ **CRITICAL REFINEMENTS APPLIED**

---

## 🎯 WHAT CHANGED

### Previous Approach (REJECTED)
- ❌ Vague "pitch-preserved tempo" without clear implementation
- ❌ No pitch adjustment feature
- ❌ No vocal/music separation features
- ❌ Risk of overpromising AI-based features

### New Approach (FINAL)
- ✅ **Clear separation of Free vs Pro features**
- ✅ **Pitch adjustment** added (Free: basic, Pro: independent)
- ✅ **Vocal Focus** added (Pro only, with clear limitations)
- ✅ **Realistic offline FFmpeg-based implementations**
- ✅ **NO AI-based promises** - all features use standard FFmpeg filters

---

## 📋 UPDATED FEATURES

### Free Tier Audio Editing
1. **Tempo adjustment** (0.5x - 2x)
   - Basic speed change
   - Affects pitch (natural behavior)
   - Uses `atempo` filter

2. **Pitch adjustment** (+/- 6 semitones)
   - Basic pitch shift
   - Affects tempo (natural behavior)
   - Uses `asetrate` + `aresample` filters

3. **Volume gain** (+/- 12dB)

4. **Fade in/out** (1-3 seconds)

5. **Silence removal**

6. **Trim** (start/end)

### Pro Tier Audio Editing (NEW)
1. **Independent tempo/pitch** ⚠️ **KEY FEATURE**
   - Change speed WITHOUT affecting pitch
   - Change pitch WITHOUT affecting tempo
   - Uses `atempo` (tempo) + `rubberband` (pitch) filters

2. **Vocal Focus** ⚠️ **NEW FEATURE**
   - Center-channel emphasis
   - Best-effort vocal isolation
   - NOT AI-based separation
   - Uses `pan` filter for channel manipulation
   - Works best on stereo recordings
   - **Clear disclaimer:** "Results vary based on source audio"

3. **Noise reduction**
   - Background noise removal
   - Uses `afftdn` filter

4. **Export presets**
   - Voice note, Podcast, Reels

---

## 🔧 TECHNICAL IMPLEMENTATION

### Pitch Adjustment (Free)

**Basic pitch shift (+2 semitones):**
```bash
ffmpeg -i input.m4a \
  -af "asetrate=44100*1.122,aresample=44100" \
  -c:a aac \
  output.m4a
```

**Calculation:**
- Semitone ratio = 2^(semitones/12)
- +2 semitones = 2^(2/12) = 1.122
- -2 semitones = 2^(-2/12) = 0.891

### Independent Tempo (Pro)

**Speed up 1.5x without changing pitch:**
```bash
ffmpeg -i input.m4a \
  -filter:a "atempo=1.5" \
  -c:a aac \
  output.m4a
```

### Independent Pitch (Pro)

**Shift pitch +2 semitones, maintain tempo:**
```bash
ffmpeg -i input.m4a \
  -af "rubberband=pitch=2" \
  -c:a aac \
  output.m4a
```

**Note:** Requires `rubberband` filter (available in `ffmpeg-kit`)

### Vocal Focus (Pro)

**Center-channel emphasis:**
```bash
ffmpeg -i input.m4a \
  -af "pan=stereo|c0=c0+0.7*c1|c1=c1+0.7*c0,highpass=f=80,lowpass=f=12000" \
  -c:a aac \
  output.m4a
```

**How it works:**
- Emphasizes center channel (where vocals typically are)
- Adds 70% of opposite channel to each channel
- Applies high-pass (80Hz) and low-pass (12kHz) filters
- **NOT AI-based** - simple channel manipulation
- Works best on stereo recordings with center-panned vocals

**Alternative approach (reduce background music):**
```bash
ffmpeg -i input.m4a \
  -af "stereotools=mlev=0.5" \
  -c:a aac \
  output.m4a
```

**Combined (Vocal Focus + Noise Reduction):**
```bash
ffmpeg -i input.m4a \
  -af "afftdn=nf=-25,pan=stereo|c0=c0+0.7*c1|c1=c1+0.7*c0,highpass=f=80,lowpass=f=12000" \
  -c:a aac \
  output.m4a
```

---

## 📝 UX COPY RULES (CRITICAL)

### ✅ DO USE:
- "Vocal Focus"
- "Reduce Background Music"
- "Best-effort isolation"
- "Works best on stereo recordings"
- "Results vary based on source audio"
- "Emphasize vocals"

### ❌ DO NOT USE:
- "Separate instruments" ❌
- "AI-powered separation" ❌
- "Remove background music completely" ❌
- "Isolate vocals" ❌ (too strong)
- "Extract vocals" ❌
- "Stem separation" ❌

### Sample UI Copy:

**Feature Name:**
```
🎤 Vocal Focus (Pro)
```

**Description:**
```
Emphasize vocals using center-channel processing.
Works best on stereo recordings. Results vary.
```

**Disclaimer (shown on first use):**
```
┌─────────────────────────────────────────┐
│  ℹ️ About Vocal Focus                   │
│                                         │
│  This feature emphasizes the center     │
│  channel where vocals are typically     │
│  located in stereo recordings.          │
│                                         │
│  • NOT AI-based separation              │
│  • Works best on stereo audio           │
│  • Results vary by source quality       │
│  • Best-effort processing               │
│                                         │
│  [Got it]                               │
└─────────────────────────────────────────┘
```

---

## 📊 UPDATED DOCUMENTS

### 1. PRODUCT_REQUIREMENTS.md ⚠️ **UPDATED**

**Section 3.1: Audio Tools**
- Added pitch adjustment to Free tier
- Added independent tempo/pitch to Pro tier
- Added Vocal Focus to Pro tier
- Added clear disclaimer about Vocal Focus limitations

**Section 5.2: Pro Tier Benefits**
- Updated "Pitch-preserved tempo" → "Independent tempo/pitch"
- Added "Vocal Focus (center-channel emphasis, best-effort isolation)"
- Added disclaimer note

### 2. AUDIO_RECORDER_FLOW.md ⚠️ **UPDATED**

**Section 2A.3: Fine-Tune Tools**
- Added pitch adjustment to Free tier
- Updated Pro tier features
- Added "Important Notes" section with disclaimers

**Section 2A.5: FFmpeg Commands**
- Added basic pitch adjustment command
- Added independent tempo command
- Added independent pitch command (rubberband)
- Added vocal focus command (pan filter)
- Added reduce background music command
- Added combined filters example

### 3. DEVELOPMENT_TASKS.md ⚠️ **UPDATED**

**TASK-026f: Implement Fine-Tune Filters**
- Added pitch adjustment (asetrate + aresample)
- Added independent tempo (atempo without pitch change)
- Added independent pitch (rubberband filter)
- Added Vocal Focus (pan filter)
- Added clear disclaimers requirement
- Estimate: 6 hours → 8 hours

**TASK-026h: Implement Pro Feature Gating**
- Added Pro check for independent tempo/pitch
- Added Pro check for vocal focus
- Added disclaimers for vocal focus
- Estimate: 3 hours → 4 hours

**TASK-026i: Test Audio Recorder End-to-End**
- Added testing for pitch features
- Added testing for vocal focus
- Added verification of disclaimers
- Estimate: 3 hours → 4 hours

**Total Sprint 6.0:** 41 hours → 45 hours (~6 days)

---

## 💰 MONETIZATION IMPACT

### Value Proposition Strengthened

**Free Tier:**
- Now includes basic pitch adjustment
- More complete audio editing suite
- Attracts more users

**Pro Tier:**
- **Independent tempo/pitch** is a high-value feature for musicians and content creators
- **Vocal Focus** is unique and valuable (even with limitations)
- Clear differentiation from free tier

### Conversion Opportunity

**Target Users:**
- Musicians (need independent pitch for practice)
- Podcasters (need vocal focus for interviews)
- Content creators (need tempo adjustment for Reels/TikTok)

**Estimated Impact:**
- +0.5% to +1% conversion boost
- Vocal Focus is a "wow" feature that justifies Pro upgrade

---

## 🚨 CRITICAL COMPLIANCE NOTES

### Play Store Safety

**✅ SAFE:**
- All features use standard FFmpeg filters (offline)
- No AI models (no data collection concerns)
- Clear disclaimers about limitations
- No overpromising

**⚠️ IMPORTANT:**
- NEVER claim "AI-powered" separation
- NEVER claim "perfect" vocal isolation
- ALWAYS show disclaimers for Vocal Focus
- ALWAYS use "best-effort" language

### Privacy Policy

**No updates needed:**
- All processing is offline
- No data collection
- No cloud uploads

---

## 🧪 TESTING CHECKLIST

### Pitch Adjustment (Free)

**Test Cases:**
- [ ] Shift pitch +6 semitones
- [ ] Shift pitch -6 semitones
- [ ] Verify tempo changes (expected behavior)
- [ ] Test on voice recording
- [ ] Test on music recording

### Independent Tempo/Pitch (Pro)

**Test Cases:**
- [ ] Speed up 1.5x without pitch change
- [ ] Slow down 0.75x without pitch change
- [ ] Shift pitch +3 semitones without tempo change
- [ ] Shift pitch -3 semitones without tempo change
- [ ] Verify Pro gate works (free users blocked)

### Vocal Focus (Pro)

**Test Cases:**
- [ ] Test on stereo recording with center-panned vocals
- [ ] Test on mono recording (should show warning)
- [ ] Test on music with vocals
- [ ] Test on music without vocals (should have minimal effect)
- [ ] Verify disclaimer is shown on first use
- [ ] Verify Pro gate works
- [ ] Verify "best-effort" language in UI

**Expected Results:**
- ✅ Works well: Stereo recordings with center-panned vocals
- ⚠️ Limited effect: Mono recordings, wide-panned vocals
- ❌ Won't work: Instrumental music (no vocals to emphasize)

---

## 📈 COMPARISON: FREE VS PRO

| Feature | Free | Pro |
|---------|------|-----|
| **Tempo** | 0.5x - 2x (affects pitch) | 0.5x - 2x (independent) |
| **Pitch** | +/- 6 semitones (affects tempo) | +/- 6 semitones (independent) |
| **Vocal Focus** | ❌ | ✅ (center-channel, best-effort) |
| **Noise Reduction** | ❌ | ✅ |
| **Export Presets** | ❌ | ✅ |
| **Ads** | ✅ | ❌ |

---

## 🎯 KEY TAKEAWAYS

### 1. Realistic Expectations
- Vocal Focus is NOT AI-based separation
- It's center-channel emphasis (simple FFmpeg filter)
- Results vary based on source audio
- Clearly communicated to users

### 2. Offline-First Maintained
- All features use FFmpeg filters
- No cloud processing
- No AI models
- Suitable for solo developer

### 3. Play Store Safe
- No overpromising
- Clear disclaimers
- Standard audio processing
- No policy violations

### 4. Strong Pro Value
- Independent tempo/pitch is unique
- Vocal Focus is a differentiator
- Clear benefits over free tier

---

## ❓ QUESTIONS & ANSWERS

**Q: Why not use AI-based vocal separation?**  
A: 
- Requires large models (100+ MB)
- Requires significant processing power
- Not suitable for offline-first app
- Not suitable for solo developer
- Play Store may flag as "AI" requiring disclosure

**Q: How effective is Vocal Focus?**  
A: 
- Works well on stereo recordings with center-panned vocals (most commercial music)
- Limited effect on mono recordings or wide-panned vocals
- NOT a replacement for professional stem separation
- Best-effort, clearly communicated to users

**Q: Can free users use pitch adjustment?**  
A: 
- Yes, basic pitch adjustment is free
- But it affects tempo (natural behavior)
- Pro users get independent pitch (no tempo change)

**Q: What's the difference between tempo and pitch?**  
A: 
- **Tempo:** Speed of playback (faster/slower)
- **Pitch:** Frequency of sound (higher/lower)
- Free: Changing one affects the other
- Pro: Change independently

**Q: Is rubberband filter available in ffmpeg-kit?**  
A: 
- Yes, rubberband is available in ffmpeg-kit-min
- It's a standard FFmpeg filter
- No additional dependencies needed

---

## 🎓 IMPLEMENTATION PRIORITY

### Phase 1: Core Features (Week 4-5)
1. ✅ Tempo adjustment (Free)
2. ✅ Pitch adjustment (Free)
3. ✅ Volume, fade, trim (Free)

### Phase 2: Pro Features (Week 5-6)
1. ✅ Independent tempo (Pro)
2. ✅ Independent pitch (Pro)
3. ✅ Vocal Focus (Pro)
4. ✅ Noise reduction (Pro)

### Phase 3: Polish (Week 6)
1. ✅ Add disclaimers for Vocal Focus
2. ✅ Test all features
3. ✅ Verify Pro gating

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Status:** Ready for Implementation
