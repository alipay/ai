# 多套餐席位订阅

同一订阅可以购买不同套餐，并为每种套餐指定席位数量，统一签约和周期续费。例如团队购买基础版 2 席和专业版 1 席，每期按各套餐单价乘数量后合计扣款。

对外使用“多套餐席位订阅”，也可按用户场景解释为“不同套餐一起订阅、统一续费”。沿用标准商品、价格、订阅创建、查询和修改接口。

## 套餐与金额

- 创建时 `items` 支持 2 至 5 项。各项 `price_id` 必须不同，每项显式传正整数 `quantity`。同一价格的席位合并到一项数量中。
- 各价格须为正金额的固定单价循环价格，周期单位和周期间隔完全一致。例如全部按月、每 1 个月扣款。涉及席位的商品配置 `unit_label`，见[席位接入](seats.md)。
- 每期总额为各项 `unit_amount × quantity` 之和，公开接口金额单位为分。创建可通过顶层 `pay_amount` 指定整单首笔实付金额，后续仍按各套餐价格和数量合计续费。
- 创建最终金额必须大于 0，并继续遵守商户适用的[创建金额与周期管控](merchant-default-controls.md)。零元订阅准入也不能用于零元创建本场景。
- 当前支持立即生效，暂不支持未来生效、试用期、灵活首周期、优惠券或学生等身份专享价格。不能把单套餐支持的组合直接应用于本场景。

## 创建订阅

先按普通流程创建商品和价格，再调用 `alipay.trade.subscription.create`。假设基础版 `unit_amount=3000`、专业版 `unit_amount=5000`，均为 `MONTH`、`interval_count=1`，以下请求每期合计 `3000 × 2 + 5000 × 1 = 11000` 分，即 110 元。

```json
{
  "customer_id": "YOUR_CUSTOMER_ID",
  "items": [
    {"price_id": "PRICE_BASIC_MONTHLY", "quantity": 2},
    {"price_id": "PRICE_PRO_MONTHLY", "quantity": 1}
  ]
}
```

处理响应中的支付签约链接，用户完成后通过订阅通知或查询确认生效。商家保存同一个 `subscription_id` 下的全部套餐及其席位数量。

## 修改套餐和数量

调用 `alipay.trade.subscription.modify`，用 `UPGRADE` 或 `DOWNGRADE` 提交整组变更。先查询当前 `items`，使用响应中的最新 `item_id`，提交时列出全部当前套餐，包括保持不变和准备删除的套餐。遗漏某项会被拒绝。

| 操作 | 请求中的订阅项 |
|---|---|
| 保持原套餐和数量 | 传当前 `item_id` 和原 `price_id`，不传数量变更字段 |
| 调整原套餐席位数 | 传当前 `item_id`、`source_quantity` 和 `target_quantity`，源数量须等于当前值，两个数量字段同时传入 |
| 更换原套餐价格 | 传当前 `item_id` 和目标 `price_id`，需要同时改数量时再传成对的数量字段 |
| 新增套餐 | 仅升级支持，传新 `price_id` 和正整数 `quantity`，不传 `item_id`、`source_quantity` 或 `target_quantity` |
| 删除原套餐 | 仅降级支持，传当前 `item_id`、当前 `source_quantity` 和 `target_quantity=0` |

已有套餐的变更项不传 `quantity`，新增套餐才使用该字段。目标价格不能重复，变更后保留 1 至 5 种套餐。保持全部套餐和数量不变的请求会被拒绝。

### 升级立即生效

- `modify_type=UPGRADE`，必须传 `preserve_billing_cycle=true`，保持原周期和扣款日期。
- 可增加席位、新增套餐，或更换为单席周期价相同或更高的价格。每个原套餐的席位数均不得减少，也不能删除原套餐。
- 目标套餐继续使用原计费周期。系统按整组目标配置及当前周期剩余权益计算本次金额，也可通过顶层 `pay_amount` 指定整单实付金额。
- 最终升级金额必须大于 0。包括从单套餐升级到多套餐的情况，不能套用普通单套餐零元升级的规则。创建阶段的 1 元下限和 1/3 比例规则不适用于升级。

例如将基础版从 2 席增加至 3 席，专业版保持 1 席。

```json
{
  "subscription_id": "YOUR_SUBSCRIPTION_ID",
  "modify_type": "UPGRADE",
  "preserve_billing_cycle": true,
  "items": [
    {"item_id": "ITEM_BASIC_CURRENT", "source_quantity": 2, "target_quantity": 3},
    {"item_id": "ITEM_PRO_CURRENT", "price_id": "PRICE_PRO_MONTHLY"}
  ]
}
```

使用接口返回的支付签约链接，完成后以 `item_update` 通知或查询中的最新 `items` 确认权益。

### 降级下周期生效

- `modify_type=DOWNGRADE`，不传 `pay_amount`，本次不收费。
- 可减少席位、删除部分套餐，或更换为单席周期价相同或更低的价格。不能增加席位或新增套餐。
- 删除某套餐时数量可设为 0，整组至少保留一种套餐。不能将所有套餐数量设为 0 来取消订阅。
- 用户完成签约确认后，当前周期继续使用原配置，目标配置下周期生效。所有保留套餐的周期须继续一致，变更不能修改共同计费周期。
- 已有待生效降级时，本周期内可继续基于当前生效 `items` 提交新的完整降级清单以覆盖原待生效方案（需用户重新确认签约），但**不能提交与当前生效套餐和数量完全相同的清单来撤销已有降级（ABA 会被拒绝）**。

例如基础版从 2 席减为 1 席，并删除专业版。两种当前套餐仍须全部列入请求。

```json
{
  "subscription_id": "YOUR_SUBSCRIPTION_ID",
  "modify_type": "DOWNGRADE",
  "items": [
    {"item_id": "ITEM_BASIC_CURRENT", "source_quantity": 2, "target_quantity": 1},
    {"item_id": "ITEM_PRO_CURRENT", "source_quantity": 1, "target_quantity": 0}
  ]
}
```

确认后查询 `pending_items` 核对下周期配置，在实际生效时根据 `item_downgrade` 通知或查询更新权益。保留一种套餐后，继续以查询返回的配置和最新标识处理后续操作。

### 从单套餐增加其他套餐

已有单套餐订阅可通过 `UPGRADE` 增加套餐。请求中列出原套餐的当前 `item_id` 和价格或成对数量字段，再加入新套餐的 `price_id` 与 `quantity`。同时满足保持原周期、原套餐数量不减少、目标周期一致及最终金额大于 0 的要求。

多套餐内的数量调整也按整组 `UPGRADE` / `DOWNGRADE` 处理，不能把每个套餐当作独立订阅分别调用单套餐扩缩容操作。

## 查询、通知和取消

- 查询和变更通知中的 `items` 展示各套餐自己的 `item_id`、真实价格和数量。遍历全部元素计算权益与金额，不能只取 `items[0]` 或将首项价格当作整单总额。
- `items` 是当前配置，`pending_items` 是仍有效的下周期待生效配置。每次变更生效后保存最新各项标识，再用其发起后续请求。
- 取消整份订阅仍用 `CANCEL`，按 `cancel_at_period_end` 选择立即或周期末取消。立即取消的退款按[取消与退款规则](api-complete.md)核对整单结果。
- 撤销周期末取消仍用 `REVERT_CANCEL`，处理接口返回的签约链接，用户确认后按通知或查询确认恢复。恢复当前配置时，原待生效降级配置失效，重新查询并更新本地记录。
- 创建结果不明时先核对已创建的订阅和实际支付签约结果。不能仅凭相同客户和相同套餐清单，承诺重复创建会返回同一订阅。
