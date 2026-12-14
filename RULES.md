# Rules in effect

What X's open-source For You algorithm does today, in plain English, with the exact source for each rule.

- **Code version:** [xai-org/x-algorithm @ 0045f53](https://github.com/xai-org/x-algorithm/tree/0045f531483f4797cfba9f326aa1faec5931761d) (December 11, 2026). Both parameter files say they were last synced with production on December 10, 2026, at 16:00:53 UTC.
- **How to read the weights:** each weight multiplies the model's *predicted probability* that this viewer takes the action. It does not multiply raw counts. One report does not cancel 234 likes ([README, August 14 update](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/README.md#notable-updates)).
- **Confidence:** "Code" means read in the source. "X staff" means a public post by X staff. "Inference" means our reading of what the code implies, not proven.

## 1. Only the first post of a thread reaches strangers (Code)

- For You drops replies and reposts from accounts the viewer doesn't follow. A switch to let some through exists and is off. Every post after the first in a thread is a reply to yourself. ([oon_retweet_reply_filter.rs](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/home-mixer/filters/oon_retweet_reply_filter.rs), [param.rs L74](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/home-mixer/params/param.rs#L74))
- The retrieval index used to find posts for strangers skips self-replies. ([phoenixRankAllCandidateProcessor.strato L477-495](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/phoenix-rankall-strato/columns/phoenix_rank_all/phoenixRankAllCandidateProcessor.strato#L477-L495))
- Even for followers, one refresh keeps one post per conversation. ([dedup_conversation_filter.rs](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/home-mixer/filters/dedup_conversation_filter.rs))

## 2. The small-account boost lasts 2 hours (Code)

`AuthorColdStart` lifts at most one post per feed refresh to about position 16. A post qualifies only if it is an original (not a reply or repost), the author has at most 50,000 followers, it is under 2 hours old, and it has fewer than 200 home-timeline views, and its language is one the viewer understands (added December 3; a post with no language code is not filtered). Among qualifying posts, a Thompson-sampling lottery on early like rate picks the winner: every view without a like lowers its odds. ([author_cold_start.rs](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/home-mixer/scorers/author_cold_start.rs#L188-L334), [language check, author_cold_start.rs L83-L131 and L356-L363](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/home-mixer/scorers/author_cold_start.rs#L83-L131), [param.rs L507-580](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/home-mixer/params/param.rs#L507-L580))

## 3. The weights (Code)

| Action | Weight |
|---|---|
| Reply from someone who follows you back (original posts only) | 20 |
| Reply | 5 |
| Quote | 5 |
| Share via DM | 5 |
| Follow the author | 4 |
| Share | 2.118 |
| Repost | 1 |
| Like | 0.708 |
| Time spent after clicking | 0.385 × predicted duration (unit not documented) |
| Watching a video after opening it | 0.005 × predicted seconds (ranker file only) |
| Time on your profile after clicking into it | 0.01 × predicted seconds (ranker file only) |
| Watching to the end (videos over 30 seconds) | 0 (new December 2; it would scale the video-watching term) |
| Open a link | 0.2 |
| Click into the profile | 0 |
| Copy link to share | 20 (set to 0 on November 13, back to 20 on November 18, 2026) |
| Not interested | -55.72 (was -53.07 until December 2) |
| Mute author | -58.8 |
| Block author | -31.2 |
| Report | -234 |

Source: [vm-ranker/params.rs L4-L150](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L4-L150), the file the README now names for the ranking service ([README.md L368](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/README.md#L368)); the home-mixer fallback scorer has the same values except that it hard-codes the video-watching and profile-time weights to 0 ([param.rs L484-L613](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/home-mixer/params/param.rs#L484-L613), [value_model.rs L41-L43](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/home-mixer/scorers/value_model.rs#L41-L43)). Mutual-follow reply boost: +15 on top of the reply weight 5 ([vm-ranker params.rs L193-L198](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L193-L198)); the older source links are [weights.rs L84-91](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/xai-value-model/weights.rs#L84-L91) and [inputs.rs L20-22](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/xai-value-model/inputs.rs#L20-L22). The 2023 "author engages with your reply = 75" weight no longer exists.

**Two ranker steps that change the weighted score (Code, December 2-5, 2026):**

- Posts carrying an automated engagement-bait label (`PROMOTES_REPLIES`, `PROMOTES_SHARES`, `PROMOTES_CLICKS`) have the matching predicted action dropped before scoring: replies; shares, DM shares and copy-link shares; clicks and time spent after clicking. ([value_model.rs L216-L240](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/scoring/value_model.rs#L216-L240), [params L345-L350](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L345-L350), [Under the Hood label text](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/under-the-hood/strato/lib/underTheHoodLabels.strato#L105-L120))
- Per-viewer debiasing is on in the ranker file (alpha 1.0): the predicted like, reply, repost, quote, click, share, copy-link and DM-share probabilities are re-centered on each viewer's own history. When it went live is not shown (Inference on the effect). ([params L363-L404](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/params.rs#L363-L404), [debias.rs L125-L149](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/scoring/debias.rs#L125-L149))

## 4. Video only counts if it's your own upload (Code + X staff)

A post enters the video index only if the post itself carries the video; quoted videos don't count ([eventProcessing.strato L393](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/phoenix-rankall-strato/lib/eventProcessing.strato#L393)). Videos under 10 seconds don't count as a valid view ([param.rs MinVideoDurationMs](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/home-mixer/params/param.rs#L605)). X says duplicate detection got 3x better in July 2026 and pays the original creator for copies ([Nikita Bier](https://x.com/nikitabier/status/2077774853650944028)).

## 5. Posts older than 48 hours leave For You (Code)

[config.rs L40](https://github.com/xai-org/x-algorithm/blob/862a1235ca4d743cc48211309ebbbcc1a5a540a3/home-mixer/params/config.rs#L40).

## 6. Low-quality AI content gets a 7-day label (Code)

An account classified as low-quality AI content gets a newly applied "SpamHighRecall" label for 7 days, which removes its posts from recommendations to non-followers. Accounts above a follower threshold skip this check; the public threshold is a placeholder ("a mock value to reduce gaming"). ([enforcement_user.yaml L118-129](https://github.com/xai-org/x-algorithm/blob/6258a1549ef808be88fba83d3b2d58364b587ee0/abuse-enforcement-service/service-lib/rules/enforcement_user.yaml#L118-L129))

The rule skips accounts already carrying the label; the change does not prove that existing labels expire sooner. Other spam rules can use different durations.

Since November 24, the enforcement service skips any action on a reply that the parent post invited. Since December 5 the code counts a reply as invited when the parent post typed a mention of the replier, is itself a reply to the replier, quotes the replier, or when the replier wrote the thread's root post; it also skips account-level decisions that rest on such replies, and skips when the parent cannot be read. Being tagged, replied to or quoted by someone means your reply to them is not acted on by these automated rules; replies to people who did not engage with you are judged as before. ([invited-core lib.rs L44-L50](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/lib.rs#L44-L50), [L116-L153](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/invited-core/src/lib.rs#L116-L153), [rules.rs L307-L314](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/service-lib/src/rules.rs#L307-L314), [safety_checks.rs L246-L259](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/abuse-enforcement-service/service-lib/src/safety_checks.rs#L246-L259))

## 7. Links: no hard-coded penalty (Code + X staff + Inference)

No rule penalizes links in the ranking code; opening a link is weighted 0.2. X staff explain that link posts get fewer likes and replies because the browser covers the post ([Nikita Bier](https://x.com/nikitabier/status/1979994223224209709)). The model learns from that behavior, so link posts still tend to rank lower (inference).

## 8. Asking for engagement is penalized (X staff)

Soliciting engagement ("I'll follow everyone who replies") 3 or more times removes an account from creator payouts; Grok detects it ([Nikita Bier](https://x.com/nikitabier/status/2077774853650944028)).

## 9. Check your own labels

[x.com/i/jf/under_the_hood](https://x.com/i/jf/under_the_hood) shows visibility labels on your account and posts.

## 10. Candidate places are allocated across retrieval sources (Code)

`EnableFairShareRanking` defaults to true. When eligible (no cached posts, a scoring sequence is present and the ranker kill switch is off), the filter divides the candidate budget proportionally across retrieval source types and keeps each source's existing order. It does not divide places equally across authors or follower sizes. No small-account boost can be inferred from its name. ([fair_share_ranking_filter.rs](https://github.com/xai-org/x-algorithm/blob/6258a1549ef808be88fba83d3b2d58364b587ee0/home-mixer/filters/fair_share_ranking_filter.rs))

## 11. Posts labeled as driving engagement artificially lose that credit (Code)

An automated system can label a post as trying to drive replies, shares or clicks. From December 4, 2026 the ranker removes the matching predicted action from that post's score, and the Under the Hood page shows the label ([engagement_labels.rs L9-L23](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/home-mixer/scorers/vm_ranker_engagement_labels.rs#L9-L23), [value_model.rs L216-L240](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/scoring/value_model.rs#L216-L240), [under_the_hood labels L105-L120](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/under-the-hood/strato/lib/underTheHoodLabels.strato#L105-L120)). How the detector decides is not in the repo. A separate demotion for out-of-network posts with many reposts per like or unusually high predicted link opens (score ×0.3) exists but is off ([negativity_demotion.rs L16-L80](https://github.com/xai-org/x-algorithm/blob/e19d150d054046b0df526ebd21ac50d818167626/vm-ranker/scoring/negativity_demotion.rs#L16-L80)).

## 12. The same post or media file shows once per refresh (Code)

Since December 10, 2026 the ranker removes a candidate whose original post, quoted post, media or identical media file (MD5 hash) already appears in a higher-scored candidate in the same refresh ([content_dedup.rs L14-L100](https://github.com/xai-org/x-algorithm/blob/0045f531483f4797cfba9f326aa1faec5931761d/vm-ranker/scoring/content_dedup.rs#L14-L100), switch [vm-ranker params.rs L352-L363](https://github.com/xai-org/x-algorithm/blob/0045f531483f4797cfba9f326aa1faec5931761d/vm-ranker/params.rs#L352-L363)). Reusing an image or video file that others already posted, or quoting a post many others are quoting, means competing for one slot. Upload your own media.

## Known unknowns

- How replies are ranked under a post is not in the repo.
- The unit of the "time spent after clicking" weight is not documented.
- `vm-ranker/params.rs` only got a production sync stamp on December 5, 2026; before that it held older values (likes 0.5, not interested -47.52). The README now names it as the ranking service's weight file, but when each of its newer settings (debiasing on, value-model computation on) went live in production is not shown.
- Since November 5 the model also predicts how long a viewer keeps watching a video after opening it and how long they stay on your profile after clicking it. They have weights of 0.005 and 0.01 in the ranker file but 0 in the home-mixer fallback, so they matter only if the ranker file is what serves the request.
- Some thresholds are deliberate placeholders in the public code.
- X has not explained the September 30, 2026 cold-start change.
- What the model does with the new per-post counts (not-interested taps, time-on-post, reports, the author's own counts) switched on December 2-5 is not shown in the repo.
