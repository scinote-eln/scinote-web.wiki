<a name="top">⛺ = to top</a>
* [Button](#button)
  * [Button types](#button-types)
  * [Button order](#button-order)
  * [Button placement](#button-placement)
* [Table](#table)
  * [Column width](#column-width)

# Button

## Button types

### Basic button
The most commonly used button.

| State                                                   | Background   | Border    | Text      |
| ------------------------------------------------------- | ------------ | --------- | --------- |
| ![Basic button normal](https://i.imgur.com/zaPOY9H.png) | `#ffffff`    | `#cccccc` | `#333333` |
| ![Basic button hover](https://i.imgur.com/FPGHfqV.png)  | `#e6e6e6`    | `#adadad` | `#333333` |
| ![Basic button active](https://i.imgur.com/HfRGTwQ.png) | `#d4d4d4`    | `#8c8c8c` | `#333333` |

### Primary button
Used for calls to action like _Create_ and _Save_.

| State                                                     | Background   | Border    | Text      |
| --------------------------------------------------------- | ------------ | --------- | --------- |
| ![Primary button normal](https://i.imgur.com/qwHg8VL.png) | `#8fd13f`    | `#83c730` | `#ffffff` |
| ![Primary button hover](https://i.imgur.com/P03036A.png)  | `#83c730`    | `#75b22b` | `#ffffff` |
| ![Primary button active](https://i.imgur.com/i2DUSz2.png) | `#5a8921`    | `#4d751c` | `#ffffff` |

[⛺](#top)

## Button order
When two buttons are placed next to each on modal windows or other components, they are arranged:
* Left side: [Primary button](#primary-button)
* Right side: [Basic button](#basic-button)

![Button pair](https://i.imgur.com/bNDCDtX.png)

[⛺](#top)

## Button placement
Buttons are almost always on the **right side**. They are on the left side only when:
* they are on a component wider than 800px and
* scroll together with their content.

![Button placement on modal window](https://i.imgur.com/tVxKwEu.png)  
_Right button placement (modal window)._

[⛺](#top)

![Button placement on wider scrollable element](https://i.imgur.com/vjPrZqA.png)  
_Left button placement (protocol steps)._

[⛺](#top)

[⛺](#top)

# Table

### Column width
When screen is wider than the table, there is a lot of extra padding that needs to be distributed among columns. Try to use a **library** for this, one that assigns extra padding to columns proportionally to their content. Also note:

#### Wide screens
* If column contains content, it gets extra padding (in addition to the padding it already has).
* If column contains actions, it gets no extra padding.

#### Narrow screens
* Entire table becomes horizontally scrollable.
* Extra padding is removed.
* Regular padding is reduced.

[⛺](#top)