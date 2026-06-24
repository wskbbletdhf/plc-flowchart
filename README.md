# 饮料自动售货机 PLC 控制系统流程图

> 投币：1角 / 5角 / 1元 | 饮料：汽水 2元 / 咖啡 3元 | 支持退币 & 缺货/余额报警

```mermaid
flowchart TD
    START(["🚀 系统启动 / 上电初始化"])
    INIT["初始化参数\n清零总金额、复位输出"]
    IDLE["🔄 待机状态\n等待投币或选择"]

    COIN_CHECK{"💰 检测到\n投币信号？"}
    COIN_1J["识别为 1角\n累加 +0.1元"]
    COIN_5J["识别为 5角\n累加 +0.5元"]
    COIN_1Y["识别为 1元\n累加 +1.0元"]
    SUM_DISPLAY["更新金额显示\n刷新当前余额"]

    BTN_CHECK{"🔘 按钮检测"}
    SODA_BTN{"🥤 汽水按钮\n按下？"}
    COFFEE_BTN{"☕ 咖啡按钮\n按下？"}
    REFUND_BTN{"💵 退币按钮\n按下？"}

    SODA_STOCK{"汽水库存\n>0？"}
    SODA_PRICE{"余额 ≥ 2元？"}
    COFFEE_STOCK{"咖啡库存\n>0？"}
    COFFEE_PRICE{"余额 ≥ 3元？"}

    ALARM_LOW{"⚠️ 余额不足\n提示灯闪烁"}
    ALARM_SODA{"⚠️ 汽水售罄\n报警输出"}
    ALARM_COFFEE{"⚠️ 咖啡售罄\n报警输出"}
    ALARM_ALL{"🚨 全部售罄\n报警通知工作人员"}

    DISPENSE_SODA["✅ 出货汽水\n扣除2元、库存-1"]
    DISPENSE_COFFEE["✅ 出货咖啡\n扣除3元、库存-1"]

    REFUND["🪙 退币中\n退回剩余金额"]
    REFUND_DONE["退币完成\n余额归零"]

    LOOP_IDLE["返回待机状态"]

    START --> INIT
    INIT --> IDLE
    IDLE --> COIN_CHECK

    COIN_CHECK -- "有投币" --> COIN_1J
    COIN_CHECK -- "无投币" --> BTN_CHECK

    COIN_1J --> SUM_DISPLAY
    COIN_5J --> SUM_DISPLAY
    COIN_1Y --> SUM_DISPLAY
    SUM_DISPLAY --> IDLE

    BTN_CHECK --> SODA_BTN
    SODA_BTN -- "否" --> COFFEE_BTN
    SODA_BTN -- "是" --> SODA_STOCK

    SODA_STOCK -- "是" --> SODA_PRICE
    SODA_STOCK -- "否" --> ALARM_SODA

    SODA_PRICE -- "是" --> DISPENSE_SODA
    SODA_PRICE -- "否" --> ALARM_LOW

    DISPENSE_SODA --> IDLE

    COFFEE_BTN -- "否" --> REFUND_BTN
    COFFEE_BTN -- "是" --> COFFEE_STOCK

    COFFEE_STOCK -- "是" --> COFFEE_PRICE
    COFFEE_STOCK -- "否" --> ALARM_COFFEE

    COFFEE_PRICE -- "是" --> DISPENSE_COFFEE
    COFFEE_PRICE -- "否" --> ALARM_LOW

    DISPENSE_COFFEE --> IDLE

    REFUND_BTN -- "是" --> REFUND
    REFUND_BTN -- "否" --> IDLE
    REFUND --> REFUND_DONE
    REFUND_DONE --> IDLE

    ALARM_SODA --> ALARM_ALL
    ALARM_COFFEE --> ALARM_ALL
    ALARM_ALL --> IDLE
    ALARM_LOW --> IDLE

    style START fill:#4CAF50,color:#fff
    style DISPENSE_SODA fill:#2196F3,color:#fff
    style DISPENSE_COFFEE fill:#2196F3,color:#fff
    style REFUND fill:#FF9800,color:#fff
    style ALARM_ALL fill:#F44336,color:#fff
    style ALARM_SODA fill:#FF5722,color:#fff
    style ALARM_COFFEE fill:#FF5722,color:#fff
    style ALARM_LOW fill:#FFC107,color:#333
```

---

## PLC I/O 地址分配表

| 地址 | 类型 | 说明 |
|------|------|------|
| X0 | 输入 | 1角硬币识别传感器 |
| X1 | 输入 | 5角硬币识别传感器 |
| X2 | 输入 | 1元硬币识别传感器 |
| X3 | 输入 | 汽水选择按钮 |
| X4 | 输入 | 咖啡选择按钮 |
| X5 | 输入 | 退币按钮 |
| X6 | 输入 | 汽水库存检测 |
| X7 | 输入 | 咖啡库存检测 |
| Y0 | 输出 | 汽水出货电机 |
| Y1 | 输出 | 咖啡出货电机 |
| Y2 | 输出 | 退币执行器 |
| Y3 | 输出 | 报警指示灯/蜂鸣器 |
| D0 | 寄存器 | 当前投币累计总额 |

---

## 控制逻辑文字说明

1. **上电初始化** → 清空金额、复位所有输出
2. **待机循环**：
   - **投币识别**：检测 X0~X2，分别累加 0.1 / 0.5 / 1.0 元到 D0
   - **汽水按钮 X3**：先查库存 X6，无货→报警；有货→判断 D0≥2，出汽水并扣款
   - **咖啡按钮 X4**：先查库存 X7，无货→报警；有货→判断 D0≥3，出咖啡并扣款
   - **退币按钮 X5**：触发 Y2，退回剩余金额，D0 清零
   - **报警**：库存不足时 Y3 输出，通知工作人员补货
