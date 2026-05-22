# Sheng Ji (升级) — Privacy Policy

**Effective date:** 2026-05-22
**Last updated:** 2026-05-22

This privacy policy describes how the Sheng Ji (升级) mobile application
("the App", "we", "our") handles your information. The App is a single-developer,
ad-free card game with optional local-network and Game Center multiplayer.
We have deliberately designed it to collect as little personal data as possible.

If anything in this policy is unclear, please contact us using the information
in the [Contact](#contact) section.

---

## 1. Summary (TL;DR)

- We do **not** run any server. There is no backend operated by us.
- We do **not** use any third-party analytics, advertising, crash-reporting,
  or tracking SDKs.
- All game data — your hands, ranks, scores, saved games, language preference —
  lives on your device's local storage, except when it is in transit between
  players during a live multiplayer match.
- Multiplayer relies on Apple's Game Center (for the online match flow) or
  your local Wi-Fi network (for LAN play). In those modes, your display name
  and gameplay actions are exchanged peer-to-peer with the other players in
  your match, the same way any normal multiplayer card game works.
- We do not ask for your real name, email, location, contacts, photos,
  microphone, or camera.

---

## 2. Information the App Handles

### 2.1 Game Center (online multiplayer only)

If you choose to play in **Online mode**, the App uses Apple's Game Center
framework (GameKit) to find other players and exchange game data. Apple — not
the App — manages the underlying identity and matchmaking. The App reads the
following from Game Center after you sign in:

- Your **Game Center display name** (so other players can see who is playing).
- Your **`gamePlayerID`** (an opaque, Apple-issued, per-Apple-ID identifier).
  We use this only to recognize the same player across reconnects and to
  match resumed games back to the right seat.

We do **not** receive your real name, email, Apple ID, or contacts. Game
Center's own privacy practices are governed by
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

### 2.2 Local Network / LAN (LAN multiplayer only)

If you choose to play in **LAN mode**, the App uses Apple's Bonjour service to
advertise and discover other devices running the App on the same Wi-Fi
network. While a LAN match is in progress, your chosen player name and your
in-game actions are transmitted directly to the other players' devices on
that network. No data leaves your local Wi-Fi.

### 2.3 Saved Games (on-device only)

When you save an in-progress game (either online or solo against AI), the App
writes the following to your device's local app storage (`UserDefaults`):

- The 4-digit room code, your chosen player display name, the players who were
  in that game, their per-round ranks, the game mode and deck count.
- If the room was set as **private**, the password you set for it (stored
  locally so you can re-host the same room).
- The game's stable identifiers (Game Center handles, where available) so the
  same humans can rejoin a resumed game.

Saved games never leave your device. They are not synced to iCloud, not sent
to us, and not shared with any third party. You can delete them at any time
by tapping the "×" next to a saved game in the Online lobby, or by
uninstalling the App.

> Note: A future version of the App may add an opt-in iCloud / CloudKit sync
> feature so that you can resume saved games on your other Apple devices. If
> and when that ships, it will be opt-in and documented in an updated version
> of this policy.

### 2.4 Preferences

The App stores your language preference (English or Chinese) and a few small
UI settings in your device's `UserDefaults`. These are never transmitted.

### 2.5 Diagnostic Logs

For debugging, the App writes plain-text diagnostic messages to the system
log (e.g., `[GameKitSession] match.didChange — player: X state: 1`). These
logs are written to Apple's standard device logs only. We do not collect them.
If you choose to share device logs with Apple (e.g., via the iOS "Share
Diagnostic" workflow), they may be reviewed by Apple under their own privacy
practices.

---

## 3. Information We Do NOT Collect

- We do **not** collect personal identifiers such as your real name, email,
  phone number, Apple ID, or device IDs.
- We do **not** access your camera, microphone, location, contacts, photos,
  health data, or motion data.
- We do **not** use any third-party analytics services (no Firebase, no
  Google Analytics, no Facebook SDK, no Mixpanel, etc.).
- We do **not** display any advertisements.
- We do **not** include any tracking SDKs as defined by Apple's App Tracking
  Transparency framework. The App **does not** track you across other apps
  or websites.

---

## 4. How Information Is Used

The limited information described above is used solely to:

- Run the gameplay you have explicitly initiated (your hand, the score, your
  rank progression).
- Connect you to other players you have explicitly chosen to play with (the
  room code matches you to a specific group).
- Restore a saved game when you tap "Resume".
- Remember your language and display preferences across launches.

We do not use any of this information for advertising, profiling, or any
purpose other than the gameplay you initiated.

---

## 5. Sharing With Third Parties

We do not sell, rent, or otherwise share your information with third parties
for advertising, marketing, or analytics. The only third-party data flows
involved in the App are:

| When | What | With whom | Why |
|---|---|---|---|
| You sign in for online play | Game Center display name & `gamePlayerID` | Apple's Game Center | Required to find opponents and route in-game data |
| You play a live online match | Your in-game actions (cards played, room messages) | The other players in that specific match | Required for them to see your moves |
| You play a live LAN match | Your in-game actions | The other devices on your local Wi-Fi in that match | Required for them to see your moves |

Apple's handling of Game Center identity is governed by their own privacy
policy and terms; we have no contractual access to that data beyond what the
GameKit SDK provides.

---

## 6. Data Retention and Deletion

- **Saved games**: stay on your device until you delete them in-app or
  uninstall the App.
- **Preferences (language, etc.)**: stay until you change them, reset your
  device, or uninstall.
- **In-match data**: exists only for the duration of the match; it is held
  in memory while you play and discarded when the match ends or you quit.
- **We hold no server-side records of you, because we operate no servers.**

To erase everything the App has stored about you, uninstall the App.

---

## 7. Children's Privacy

The App is suitable for general audiences. We do not knowingly collect any
personal information from children. Because the App does not collect personal
information from anyone (per Section 3), it does not knowingly collect any
from children either. If a parent or guardian believes the App somehow holds
information about their child, please contact us and we will investigate.

---

## 8. Security

Because the App's data lives on your device, its security depends primarily
on your device's own protections (passcode, Face ID/Touch ID, automatic
backups, etc.). In-match data sent over Game Center travels over Apple's
own encrypted P2P channel; in-match data sent over LAN travels over your
own Wi-Fi network (we recommend playing on a trusted network).

---

## 9. Your Rights

Because we operate no server and store no personal information about you on
our end, there is no remote database for us to access on your behalf. You
can:

- **See** all data the App holds about you by browsing the App's saved-games
  list (Online lobby → "Resume Game") and Settings.
- **Delete** any saved game from the saved-games list, or all data by
  uninstalling.
- **Withdraw** from online play at any time by signing out of Game Center
  on your device, by ending the match, or by uninstalling.

Depending on your jurisdiction (e.g., the EU's GDPR, California's CCPA),
you may have additional rights to access, correct, or delete personal data.
Because the App does not collect personal data centrally (see Section 3),
these rights are satisfied by the on-device controls above. If you live in
a jurisdiction with additional requirements and have questions, contact us.

---

## 10. International Users

The App can be used worldwide. Because we do not transmit your data to any
server, no cross-border transfer of your personal data by us occurs. Apple's
Game Center service may transfer data internationally per Apple's own
policies.

---

## 11. Changes to This Policy

We may update this policy from time to time, for example if the App adds new
features that change what data is involved. The "Last updated" date at the
top of this document will reflect any changes. Material changes will be
announced in the App's release notes on the App Store.

---

## 12. Contact

If you have any questions about this privacy policy, please contact:

- **Developer:** [Your name or studio]
- **Email:** [your-app-contact@example.com]
- **Support page:** [Optional URL]

---

# Sheng Ji (升级) — 隐私政策（简体中文）

**生效日期：** 2026-05-22
**最后更新：** 2026-05-22

本政策说明升级 (Sheng Ji) 应用（"本应用"）如何处理您的信息。本应用为单
开发者制作、无广告的卡牌游戏，支持本地局域网与 Apple Game Center 联机
两种多人模式。我们刻意将所收集的数据降至最低。

## 1. 摘要

- 我们**不**运营任何服务器，没有由我们维护的后端。
- 我们**不**接入任何第三方分析、广告、崩溃统计或追踪 SDK。
- 您的牌面、级别、保存的牌局、语言偏好等数据，仅保存在您的设备本地存储
  内；只有在与其他玩家进行联机对局时，相关数据才会在玩家之间传输。
- 联机模式依赖 Apple 的 Game Center 或您所在的本地 Wi-Fi 网络。本应用
  与对手之间交换的，是您的 Game Center 显示名与您的出牌行为，与任何常
  规多人卡牌游戏的工作方式相同。
- 我们不会询问您的真实姓名、邮箱、地理位置、通讯录、照片、麦克风或摄像头。

## 2. 应用所涉及的信息

### 2.1 Game Center（仅限联机模式）

当您选择 **联机模式** 时，本应用通过 Apple 的 Game Center 框架
(GameKit) 来寻找其他玩家并交换对局数据。底层身份与匹配由 Apple 管理，
而非本应用。本应用在您登录 Game Center 后会读取：

- 您的 **Game Center 显示名**，以便其他玩家看到对手是谁。
- 您的 **`gamePlayerID`**（由 Apple 颁发的、与 Apple ID 绑定的不可直接
  识别的标识符），用于在断线重连和恢复牌局时让您回到正确的座位。

我们**不会**收到您的真实姓名、邮箱、Apple ID 或通讯录。Game Center 本
身的隐私实践适用
[Apple 隐私政策](https://www.apple.com/legal/privacy/)。

### 2.2 局域网（仅限 LAN 模式）

当您选择 **LAN 模式** 时，本应用使用 Apple 的 Bonjour 服务在同一 Wi-Fi
下广告与发现其他运行本应用的设备。对局期间，您的玩家名与出牌动作仅在该
Wi-Fi 网络内的对局参与者之间直接传输，不会离开您的本地网络。

### 2.3 保存的牌局（仅限本机）

当您保存一局对局时，本应用会将以下信息写入设备本地存储（`UserDefaults`）：

- 4 位房间号、您选择的玩家显示名、对局中的玩家、各回合等级、游戏模式与
  副牌数量；
- 若房间设为 **私密**，则保存您设置的密码（仅本地保存，便于您重开同一
  房间）；
- 玩家的稳定标识（已知时为 Game Center 标识），用于恢复牌局时把同一名
  玩家映射回正确座位。

保存的牌局不会离开您的设备；不会同步到 iCloud，不会发送给我们，也不会
共享给任何第三方。您随时可以在联机大厅"恢复游戏"列表中点击"×"逐项删除，
或卸载本应用全部删除。

> 注：未来版本可能新增可选的 iCloud / CloudKit 同步，以便您在自己的多
> 台 Apple 设备之间继续保存的牌局。届时此功能将为可选开启，并会更新本
> 政策说明。

### 2.4 偏好设置

本应用会在 `UserDefaults` 中保存您的语言偏好（英文 / 中文）及少量 UI 设
置。这些信息不会被外发。

### 2.5 诊断日志

为便于调试，本应用会向系统日志写入若干诊断信息（例如
`[GameKitSession] match.didChange ...`）。这些日志仅写入 Apple 标准设
备日志，我们并不收集。若您主动通过 iOS 的"共享诊断"流程将日志发送给
Apple，则受 Apple 的隐私实践约束。

## 3. 我们**不**收集的信息

- 不收集真实姓名、邮箱、电话号码、Apple ID、设备标识等个人识别信息；
- 不访问摄像头、麦克风、地理位置、通讯录、照片、健康数据或运动数据；
- 不接入任何第三方分析服务（如 Firebase、Google Analytics、Facebook
  SDK 等）；
- 不展示任何广告；
- 不包含 Apple 应用追踪透明度 (ATT) 定义下的任何追踪 SDK。

## 4. 信息用途

上文所述的极少量信息仅用于：

- 进行您主动发起的对局（您的手牌、积分、级别）；
- 把您连接到您主动选择的对手（通过房间号匹配特定的玩家组）；
- 在您点击"恢复"时还原已保存的牌局；
- 记住您的语言与显示偏好。

我们**不**将这些信息用于广告、画像或您未发起的任何其他用途。

## 5. 与第三方的数据共享

我们不出售、出租或以广告、营销、分析为目的与第三方共享您的信息。本应用
涉及的第三方数据流仅限：

| 场景 | 内容 | 对象 | 原因 |
|---|---|---|---|
| 登录联机 | Game Center 显示名与 `gamePlayerID` | Apple Game Center | 匹配对手并路由对局数据 |
| 联机对局进行中 | 您的出牌动作等 | 同一对局中的其他玩家 | 对手需要看到您的操作 |
| LAN 对局进行中 | 您的出牌动作等 | 同一 Wi-Fi 中的对局参与者 | 同上 |

Apple 对 Game Center 身份信息的处理依据其自身隐私政策与服务条款，我们
通过 GameKit SDK 之外没有任何对该数据的合同性访问权限。

## 6. 数据保留与删除

- **保存的牌局**：保存在您的设备本地，直到您在应用内删除或卸载应用。
- **偏好设置**：保留至您主动更改、重置设备或卸载。
- **对局中的数据**：仅存在于对局进行期间，对局结束或您退出后即丢弃。
- **我们不持有任何服务端数据**，因为我们不运营服务器。

如需彻底擦除应用所保存的全部内容，请卸载本应用。

## 7. 未成年人隐私

本应用面向一般用户。我们不会主动收集任何用户（包括未成年人）的个人信
息。因为我们整体上不收集个人信息（见第 3 节），所以也不会知情收集来自
未成年人的信息。如果家长或监护人认为本应用以某种方式存有其孩子的信息，
请联系我们核实。

## 8. 安全

由于本应用的数据均位于您的设备，其安全性主要取决于设备本身的防护（密
码、Face ID / Touch ID、备份等）。通过 Game Center 传输的对局数据走 Apple
自身的加密 P2P 通道；通过 LAN 传输的对局数据走您自己的 Wi-Fi 网络（我
们建议在受信任的网络下进行对局）。

## 9. 您的权利

由于我们不运营服务器、不在云端保存您的个人信息，没有需要远程访问的数
据库。您可以：

- **查看**应用所保存的数据：在"联机大厅 → 恢复游戏"列表与设置中浏览；
- **删除**任意保存的牌局，或通过卸载应用删除全部数据；
- **退出**联机：随时在设备上退出 Game Center、退出当前对局或卸载应用。

若您所在地区（如欧盟 GDPR、加州 CCPA）赋予您额外的访问、更正、删除权
利：由于本应用不在端外集中存储个人数据（见第 3 节），上述设备端控制方
式即可满足这些权利。如有疑问，请通过下方信息联系我们。

## 10. 国际用户

本应用可在全球使用。由于我们不向任何服务器传输您的数据，我们本身不会
跨境传输您的个人数据。Apple Game Center 服务可能依其自身政策跨境传输
数据。

## 11. 政策变更

我们可能不时更新本政策（例如应用新增功能影响所涉及的数据时）。本文档
顶端的"最后更新"日期会反映任何更改。重大更新将在 App Store 的版本更
新日志中说明。

## 12. 联系方式

如对本隐私政策有任何疑问，请联系：

- **开发者：** [姓名或工作室名称]
- **邮箱：** [your-app-contact@example.com]
- **支持页面：** [可选 URL]


# ShengjiEngine Support
Please contact Ying Liu via yliushengji@gmail.com
如有问题或反馈请联系Ying Liu: yliushengji@gmail.com
