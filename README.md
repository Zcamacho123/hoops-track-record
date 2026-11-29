# Daily prediction fingerprints

Study covers registry, facts, eligibility, sources, decisions and grades. Results covers predictions.moneyline_v2_forecast, predictions.prop_forecast, predictions.morning_forecast, predictions.challenge, predictions.challenge_decision, predictions.challenge_settlement, predictions.market_reference.

Neither chain freezes read-time grades derived from core box scores. Content is SHA256 of the table-to-row-arrays object. In UTC, study rows sort by logged_at,to_jsonb(row)::text; results rows sort by logged_at then their primary key, using the frozen v1 column projection documented in the engineering guide. Canonical JSON sorts keys, uses compact separators, ASCII escapes, no NaN, and a trailing newline. Chain hash covers day (ISO), previous_sha256, content_sha256 and counts. First previous is 64 zeroes. Empty days are sealed. Export row hashes use the same JSON encoding over the exported row excluding row_sha256; dates use ISO strings. Public timestamps begin when published; historical seals alone do not prove historical publication.

Results v1 columns (ordered first by logged_at, then the first listed key):

predictions.moneyline_v2_forecast: forecast_id, bundle_id, game_id, planned_cutoff, scheduled_tip, feature_as_of, probability, price_probability, price_books, price_quote_age_minutes, price_line_age_minutes, roster_bundle_id, roster_probability, feature_payload, feature_canonical, feature_sha256, source_payload, source_canonical, source_sha256, logged_at, actor
predictions.prop_forecast: forecast_id, bundle_id, game_id, player_id, team_id, prop_type, planned_cutoff, scheduled_tip, feature_as_of, injury_status, pmf, mean, median, q05, q10, q25, q75, q90, q95, minutes_q, line_value, line_observed_at, line_book_count, p_over, p_push, p_under, feature_payload, feature_canonical, feature_sha256, source_payload, source_canonical, source_sha256, logged_at, actor
predictions.morning_forecast: forecast_id, bundle_id, game_id, slate_date, scheduled_tip, probability, feature_as_of, feature_sha256, feature_payload, feature_canonical, payload_sha256, payload_canonical, logged_at, actor
predictions.challenge: challenge_id, slug, title, mode, headline, rule, rule_sha256, start_wallet, target, fee_rate, first_night, logged_at, actor
predictions.challenge_decision: decision_id, challenge_id, night, decided_at, kind, attempt, wallet_before, stake, fee, game_id, player_id, team_id, prop_type, threshold, vendor, american_odds, decimal_odds, quote_observed_at, scheduled_tip, p_book, books, avg10, candidates, inputs, inputs_sha256, logged_at, actor
predictions.challenge_settlement: settlement_id, decision_id, result, stat_value, payout, wallet_after, box_score_sha256, logged_at, actor
predictions.market_reference: reference_id, kind, game_id, as_of, player_id, prop_type, line, p_home, p_over, books, quote_observed_at, logged_at, actor
