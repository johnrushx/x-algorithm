# X Algorithm: Go Viral Guide

> Based on the open-source X recommendation algorithm codebase

---

## How Your Post Gets Ranked

```
Your Post → ML Model predicts 19 engagement types → Weighted Score → Diversity Penalty → Feed Position
```

The algorithm predicts how likely users are to engage, then multiplies by weights:

```rust
// From home-mixer/scorers/weighted_scorer.rs
Final Score =
    (reply_score × REPLY_WEIGHT) +
    (retweet_score × RETWEET_WEIGHT) +
    (favorite_score × FAVORITE_WEIGHT) +
    (quote_score × QUOTE_WEIGHT) +
    (dwell_time × DWELL_TIME_WEIGHT) +
    (follow_author_score × FOLLOW_WEIGHT) +
    // ... 13 more signals
    (block_author_score × BLOCK_WEIGHT) +     // NEGATIVE
    (report_score × REPORT_WEIGHT)            // NEGATIVE
```

---

## DO's: Maximize Your Reach

### 1. Trigger Replies (Highest Signal)
The model heavily weights reply probability. Posts that spark conversation win.

```rust
// From home-mixer/scorers/phoenix_scorer.rs
pub reply_score: Option<f64>,  // Reply probability - strong positive signal
```

**What works:** Ask questions, share hot takes, post incomplete thoughts that invite correction.

### 2. Get Retweets and Quotes
Sharing signals = value signals.

```rust
pub retweet_score: Option<f64>,    // Repost probability
pub quote_score: Option<f64>,      // Quote probability
pub share_score: Option<f64>,      // Share probability
pub share_via_dm_score: Option<f64>, // DM share probability
```

**What works:** Post shareable insights, threads worth bookmarking, stats/data visualizations.

### 3. Maximize Dwell Time
The algorithm tracks how long people stop scrolling on your post.

```rust
pub dwell_score: Option<f64>,      // Did user pause on post?
pub dwell_time: Option<f64>,       // HOW LONG they paused (seconds)
```

**What works:**
- Longer posts that take time to read
- Images that require inspection
- Videos (but see rule below)

### 4. Videos Must Be Long Enough
Short videos get ZERO video quality view weight:

```rust
// From home-mixer/scorers/weighted_scorer.rs
fn vqv_weight_eligibility(candidate: &PostCandidate) -> f64 {
    match candidate.video_duration_ms {
        Some(d) if d >= params::MIN_VIDEO_DURATION_MS => params::VQV_WEIGHT,
        _ => 0.0,  // Short/no video = NO video boost
    }
}
```

**What works:** Videos long enough to trigger "quality view" metrics. Very short clips get no video boost.

### 5. Trigger Profile Clicks and Follows
These are strong interest signals:

```rust
pub profile_click_score: Option<f64>,   // Clicked your profile
pub follow_author_score: Option<f64>,   // Followed you after seeing post
```

**What works:** Establish expertise, tease more content, have a compelling bio.

### 6. Post From Followed Accounts (In-Network Boost)
Posts from accounts users follow get full score; out-of-network gets penalized:

```rust
// From home-mixer/scorers/oon_scorer.rs
let updated_score = match candidate.in_network {
    Some(false) => base_score * OON_WEIGHT_FACTOR,  // Reduced score
    _ => base_score,  // Full score for followed accounts
};
```

**What works:** Build your follower base. Your posts reach followers at full strength.

### 7. Include Engaging Media
Photo expansion is tracked:

```rust
pub photo_expand_score: Option<f64>,  // User expanded your image
```

**What works:** Post images that users want to see in full size.

---

## DON'Ts: Avoid Deboosts

### 1. Don't Trigger "Not Interested"
This signal has NEGATIVE weight and tanks your score:

```rust
// From home-mixer/scorers/weighted_scorer.rs (negative weights section)
+ Self::apply(s.not_interested_score, p::NOT_INTERESTED_WEIGHT)  // NEGATIVE
```

**Avoid:** Clickbait, misleading content, off-topic posts that annoy your audience.

### 2. Don't Get Blocked or Muted
Blocks and mutes are the strongest negative signals:

```rust
+ Self::apply(s.block_author_score, p::BLOCK_AUTHOR_WEIGHT)   // STRONG NEGATIVE
+ Self::apply(s.mute_author_score, p::MUTE_AUTHOR_WEIGHT)     // STRONG NEGATIVE
```

**Avoid:** Harassment, spam, annoying reply patterns, posting too frequently about one topic.

### 3. Don't Get Reported
Reports are nuclear:

```rust
+ Self::apply(s.report_score, p::REPORT_WEIGHT)  // STRONGEST NEGATIVE
```

**Avoid:** Anything that violates ToS or makes users want to report you.

### 4. Don't Spam From Same Account
Author diversity scoring penalizes your 2nd, 3rd, 4th posts exponentially:

```rust
// From home-mixer/scorers/author_diversity_scorer.rs
fn multiplier(&self, position: usize) -> f64 {
    // Exponential decay: each additional post from same author scores LESS
    (1.0 - self.floor) * self.decay_factor.powf(position as f64) + self.floor
}
// Position 0: 100% score
// Position 1: ~55% score
// Position 2: ~32% score
// Position 3+: approaches floor (~10%)
```

**Avoid:** Posting 10 tweets in a row. Space them out or your later posts get crushed.

### 5. Don't Post Old Content
Age filter removes posts beyond a threshold:

```rust
// From home-mixer/filters/age_filter.rs
if age > MAX_POST_AGE {
    remove_post()  // Completely filtered out
}
```

**Avoid:** Don't expect old posts to resurface. Freshness matters.

### 6. Don't Use Muted Keywords
Posts with user-muted keywords are completely filtered:

```rust
// From home-mixer/filters/muted_keyword_filter.rs
if tweet_text matches muted_keywords {
    remove_post()  // GONE - never shown to that user
}
```

**Avoid:** Overusing controversial/political terms that many users mute.

### 7. Don't Repost What's Already Been Seen
Duplicate detection removes reposts of content users already saw:

```rust
// From home-mixer/filters/retweet_dedup_filter.rs
if !seen_tweet_ids.insert(retweeted_id) {
    remove_post()  // Second repost of same content = removed
}
```

**Avoid:** Retweeting viral content late - users who saw it won't see your retweet.

---

## The Complete Scoring Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│ 1. FILTERING (Posts completely removed)                     │
│    • Too old                                                │
│    • From blocked/muted authors                            │
│    • Contains muted keywords                               │
│    • Duplicate retweets                                    │
│    • Already seen by user                                  │
│    • Failed safety checks (spam/violence/deleted)          │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. ML SCORING (Phoenix/Grok Transformer)                    │
│    • Predicts 19 engagement probabilities per post         │
│    • Based on YOUR history + post features                 │
│    • No hand-engineered features - pure ML                 │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. WEIGHTED COMBINATION                                     │
│    • Multiply each probability by its weight               │
│    • Sum positive signals                                  │
│    • Subtract negative signals (block/mute/report/etc)     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. DIVERSITY PENALTY                                        │
│    • 2nd post from same author: ~55% score                 │
│    • 3rd post from same author: ~32% score                 │
│    • 4th+: approaches ~10% floor                           │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 5. OUT-OF-NETWORK PENALTY                                   │
│    • Posts from accounts you DON'T follow: reduced score   │
│    • Posts from accounts you follow: full score            │
└─────────────────────────────────────────────────────────────┘
                            ↓
                    TOP K SELECTION
                    (Your "For You" feed)
```

---

## Quick Reference

| Signal | Type | Impact |
|--------|------|--------|
| Replies | Positive | High |
| Retweets | Positive | High |
| Quotes | Positive | High |
| Follows | Positive | High |
| Likes | Positive | Medium |
| Dwell time | Positive | Medium |
| Profile clicks | Positive | Medium |
| Shares/DMs | Positive | Medium |
| Video quality views | Positive | Medium (if long enough) |
| Not Interested | **Negative** | High |
| Mute | **Negative** | Very High |
| Block | **Negative** | Very High |
| Report | **Negative** | Extreme |
| Same author spam | **Penalty** | Exponential decay |
| Out of network | **Penalty** | Score multiplier < 1 |

---

## TL;DR

**DO:** Write posts that make people reply, share, and stop scrolling. Build followers.

**DON'T:** Annoy people (blocks/mutes kill you), spam (diversity penalty), or use muted keywords (complete filter).

The algorithm is pure ML - it learns what works by watching billions of engagements. There's no magic hack, just: **create content people genuinely want to engage with**.
