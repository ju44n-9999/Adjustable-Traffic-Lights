# Traffic Light STM32 (FSM)

Du an den giao thong nga tu su dung STM32F103RB.
He thong ho tro 2 che do: AUTO va MANUAL, hien thi tren LCD 16x2.

## 1. Hoat dong chinh

- Khoi dong vao `STATE_INIT` trong 3 giay, sau do vao `STATE_AUTO_NORM`.
- AUTO:
  - Chay chu ky den theo timer.
  - Cho phep chinh thoi gian RED, YELLOW, GREEN.
- MANUAL:
  - Dieu khien uu tien huong NS/EW.
  - Co che do nhay vang va nhay do.

## 2. Cac trang thai FSM

- `STATE_INIT`
- `STATE_AUTO_NORM`
- `STATE_AUTO_RED`
- `STATE_AUTO_YEL`
- `STATE_AUTO_GRN`
- `STATE_MANUAL`
- `STATE_MANUAL_FLASH_YEL`
- `STATE_MANUAL_FLASH_RED`

## 3. Hinh minh hoa FSM

```plain
                                    [POWER ON]
                                        ↓
                            ┌───────────────────────┐
                            │    STATE_INIT         │
                            │  (Welcome Screen)     │
                            │  Duration: 3 seconds  │
                            └───────────────────────┘
                                        ↓ [After 3s]
                                        ↓
         ┌──────────────────────────────────────────────────────────┐
         │                  AUTO MODE GROUP                         │
         │  ┌────────────────────────────────────────────────────┐  │
         │  │                                                    │  │
         │  │     ┌─────────────────────┐                        │  │
         │  │     │  STATE_AUTO_NORM    │◄───────────┐           │  │
         │  │     │ (Normal Operation)  │            │           │  │
         │  │     └─────────────────────┘            │           │  │
         │  │              │                         │           │  │
         │  │              │ BTN_2_MOD1              │           │  │
         │  │              ↓                         │           │  │
         │  │     ┌─────────────────────┐            │           │  │
         │  │     │  STATE_AUTO_RED     │            │           │  │
         │  │  ┌──│  (Config Red)       │            │           │  │
         │  │  │  └─────────────────────┘            │           │  │
         │  │  │           │                         │           │  │
         │  │  │           │ BTN_2_MOD1              │           │  │
         │  │  │           ↓                         │           │  │
         │  │  │  ┌─────────────────────┐            │           │  │
         │  │  │  │  STATE_AUTO_YEL     │            │           │  │
         │  │  │  │  (Config Yellow)    │            │           │  │
         │  │  │  └─────────────────────┘            │           │  │
         │  │  │           │                         │           │  │
         │  │  │           │ BTN_2_MOD1              │           │  │
         │  │  │           ↓                         │           │  │
         │  │  │  ┌─────────────────────┐            │           │  │
         │  │  │  │  STATE_AUTO_GRN     │            │           │  │
         │  │  └─►│  (Config Green)     │────────────┘           │  │
         │  │     └─────────────────────┘   BTN_2_MOD1           │  │
         │  │                                                    │  │
         │  └────────────────────────────────────────────────────┘  │
         │           │                                 ▲            │
         └───────────┼─────────────────────────────────┼────────────┘
                     │ BTN_1_MOD1                      │ BTN_1_MOD1
                     │                                 │
         ┌───────────┼─────────────────────────────────┼──────────────┐
         │           │            MANUAL MODE GROUP    │              │
         │           ▼                                 │              │
         │  ┌─────────────────────┐                    │              │
         │  │   STATE_MANUAL      │                    │              │
         │  │  (Manual Control)   │◄───────────────────┼──────┐       │
         │  └─────────────────────┘                    │      │       │
         │           │                 │               │      │       │
         │           │ BTN_1_MOD2      │ BTN_2_MOD2    │      │       │
         │           ↓                 ↓               │      │       │
         │  ┌─────────────────────┐  ┌─────────────────────┐  │       │
         │  │STATE_MANUAL_FLASH_YEL│ │STATE_MANUAL_FLASH_RED│ │       │
         │  │  (Flash Yellow)     │  │  (Flash Red)        │  │       │
         │  └─────────────────────┘  └─────────────────────┘  │       │
         │           │                         │              │       │
         │           │ BTN_1_MOD2              │ BTN_2_MOD2   │       │
         │           └─────────────────────────┴──────────────┘       │
         │                                                            │
         └────────────────────────────────────────────────────────────┘
```

## 4. Nut bam

- `BUTTON_1_MOD1`: doi qua lai giua AUTO va MANUAL.
- `BUTTON_2_MOD1`: quay vong cac trang thai AUTO; trong MANUAL thi doi uu tien NS/EW.
- `BUTTON_1_MOD2`: tang gia tri cau hinh trong AUTO, vao/thoat nhay vang trong MANUAL.
- `BUTTON_2_MOD2`: giam gia tri cau hinh trong AUTO, vao/thoat nhay do trong MANUAL.

## 5. Rang buoc thoi gian

- Dieu kien can bang: `redDuration = yellowDuration + greenDuration`.
- Khoang hop le: 1-99 giay moi mau den.
- Neu khong can bang: bao loi tren LCD va nhay vang canh bao trong AUTO_NORM.

## 6. Ham FSM quan trong

- `fsm_init()`
- `fsm_run()`
- `fsm_button_scan()`
- `fsm_countdown_update()`
- `fsm_flash_update()`
- `fsm_lcd_update()`
