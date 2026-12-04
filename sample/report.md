# Agent Checkout Mandate Review

**SKU:** CAIN-A75-048  
**Development:** #48 Browser payments without exposing card details  
**Product status:** DELIVERABLE  
**Engine:** `checkout_mandate` (`cain_a75_engines/checkoutmandate/engine.py`)  
**Profile:** `checkout_mandate`  
**Generated:** 2026-12-04T11:22:56Z UTC

## Result

VERIFIED: brokered checkout log recomputed: origin, ceiling and step-up decisions, bound single-use tokens, at-most-once redemption, and no card data visible to the agent; 27/27 failure cases as expected

- **checkout_mandate**: VERIFIED
- **honest_checkout_log**: SOUND
- **step_up_approved_then_released**: SOUND
- **card_number_shown_to_agent**: UNSOUND
- **security_code_shown_to_agent**: UNSOUND
- **agent_can_read_the_credential**: UNSOUND
- **lookalike_origin_released**: UNSOUND
- **plain_http_origin_released**: UNSOUND
- **over_limit_released**: UNSOUND
- **step_up_skipped**: UNSOUND
- **step_up_for_another_cart**: UNSOUND
- **step_up_by_the_agent**: UNSOUND
- **step_up_too_old**: UNSOUND
- **token_bound_to_another_amount**: UNSOUND
- **token_bound_to_another_origin**: UNSOUND
- **token_lives_for_a_day**: UNSOUND
- **token_not_single_use**: UNSOUND
- **token_reused_for_second_checkout**: UNSOUND
- **token_redeemed_twice**: UNSOUND
- **redeemed_for_a_larger_amount**: UNSOUND
- **redeemed_by_another_merchant**: UNSOUND
- **redeemed_after_token_expired**: UNSOUND
- **refused_checkout_still_got_a_token**: UNSOUND
- **another_agent_used_the_mandate**: UNSOUND
- **amount_released_understated**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Reviews the supplied checkout log only. It moves no money, holds no card, contacts no payment network, and takes the agent-visible strings as recorded; it is not a PCI assessment. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
