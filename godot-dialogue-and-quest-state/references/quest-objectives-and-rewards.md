# Quest objectives and rewards

Load when defining objective trees, progress rules, and reward transactions.

## Objective shape

```gdscript
class Objective:
	var id: StringName
	var kind: StringName      # talked_to, item_collected, item_delivered, station_used, area_entered
	var params: Dictionary    # ids, counts, slot ids
	var required_count: int
```

- Objectives are matched against `dialogue_event` and world signals by `kind` + `params`, not by string comparisons on dialogue text.
- `progress` is a count. Completion fires once when `progress >= required_count`.
- Repeating the same event after completion is ignored. Track consumed event ids for idempotency.

## Groups and order

- `all` group: completes when every child completes. `any` group: completes on the first child.
- Order is expressed as `requires` on a child, e.g. `deliver_item` requires `collect_item`. Do not enforce order with delays.
- A group never partially completes its parent. If one child fails, the group stays active and reports the blocking child id.

## States

- `INACTIVE → ACTIVE → COMPLETED` or `ACTIVE → FAILED`.
- `INACTIVE` objectives ignore events. This prevents early actions from counting toward a quest not yet accepted.
- State changes emit `quest_changed(quest_id, from, to)`; UI and camera react to that signal.

## Rewards

- On all objectives complete, build a reward transaction using the inventory skill: validate capacity, then grant all items, then emit one `inventory_changed`.
- If validation fails, keep the quest `ACTIVE` and emit `reward_blocked(reason)`. Do not grant half the rewards.
- Mark the reward transaction id as consumed so a reload or duplicate completion cannot grant again.
- Reward state and quest state are saved together with a version field.

## Checklist

- [ ] Objectives match typed events by kind and params.
- [ ] Progress idempotent; duplicate events ignored after completion.
- [ ] Order from `requires`, not timers.
- [ ] Rewards atomic and deduplicated; failure leaves quest active.
- [ ] State transitions emit one signal; UI reacts to it.
