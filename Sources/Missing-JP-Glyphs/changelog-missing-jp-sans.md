# Changelog for Missing JP Sans

## 2026-12-27 *(v0.011)*
*This update includes partial support for the 艹 radical within the [Educational 1 list in the Glyphs app](https://github.com/3type/glyphs-han), plus some adjustments to existing glyphs.*

### Glyphs added

| Glyph name | Character | Notes                                                                                                                                |
| ---------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| uni6253    | 打         |                                                                                                                                      |
| uni625B    | 扛         |                                                                                                                                      |
| uni6D31    | 洱         | Partially based on 佴 uni4F74-CN glyph                                                                                                |
| uni827E    | 艾         | Bottom 乂 component is based on uni827E-TW which has some elements of the unreleased JP glyph                                         |
| uni82E6    | 苦         |                                                                                                                                      |
| uni82F1    | 英         | Glyph loosely based on uni82F1-TW which has some elements of the unreleased JP glyph                                                 |
| uni8302    | 茂         | Bottom 戊 component is based on uni8302-TW which has some elements of the unreleased JP glyph                                         |
| uni8303    | 范         | Bottom 氾 component is based on uni8303-TW which has some elements of the unreleased JP glyph                                         |
| uni8377    | 荷         | Bottom 何 component is based on uni8377-TW which has some elements of the unreleased JP glyph                                         |
| uni8389    | 莉         | Bottom 利 component is based on uni8389-TW which has some elements of the unreleased JP glyph, however, the JP-style component is moved to match the CN glyph position |
| uni83AB    | 莫         |                                                                                                                                      |

### Glyphs modified
| Glyph name | Character | Notes                                                                                                                                                  |
| ---------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| uni4E0D    | 不         | Reverted ExtraLight to original CN glyph as the unreleased JP glyph is likely identical, but adjusted the position of the last 丶 drop stroke in Heavy. |
| uni4F53    | 体         | Redesigned left 亻 radical to JP-style                                                                                                                  |
| uni4F8D    | 侍         | Redesigned left 亻 radical to JP-style                                                                                                                  |
| uni4F91    | 侑         | Redesigned left 亻 radical to JP-style                                                                                                                  |
| uni671F    | 期         | Further minor adjustments to separate the two components |
| uni6D12    | 洒         | Adjusted the balance of the 氵 radical while keeping JP design                                                                                          |
| uni8349    | 草         | The bottom 早 component from the uni8349-TW glyph is now being used as it looks a lot closer to the original unreleased JP glyph                        |
| uni8DEB    | 跫         | Used the TW glyph as the base for the bottom 足 component as it looks closer to the original unreleased uni8DEB-JP glyph                                |
| uni9152    | 酒         | Adjusted the balance of the 氵 radical while keeping JP design                                                                                          |

## 2026-09-12 *(v0.010)*
*This update includes characters that belong to the 肉月 radical, and also covers miscellaneous Simplified-only characters; all those are in the [Educational 1 list in the Glyphs app](https://github.com/3type/glyphs-han). In addition, there are some adjustments to existing glyphs, especially characters with the 亻 radical to replace the CN radical design with JP design, and design and proportional adjustments to the other characters while keeping the JP shapes.*

*In addition, the OTF and TTF font filenames would now not have dashes on the family name, because dashes are reserved for separating the weight name from the family name, so it is* WIPSHDCMissingJPGlyphs-ExtraLight.otf *instead of* WIPSHDC-Missing-JP-Glyphs-ExtraLight.otf, *for example. This is to comply with modern OpenType and PostScript specifications.*

### Glyphs added

| Glyph name | Character | Notes                                                                                       |
| ---------- | --------- | ------------------------------------------------------------------------------------------- |
| uni5185    | 内         |                                                                                             |
| uni51B3    | 决         |                                                                                             |
| uni5265    | 剥         | Glyph partially based on uni525D-JP 剝                                                       |
| uni52B1    | 励         |                                                                                             |
| uni5389    | 厉         |                                                                                             |
| uni5434    | 吴         |                                                                                             |
| uni54CD    | 响         |                                                                                             |
| uni5631    | 嘱         |                                                                                             |
| uni56ED    | 园         |                                                                                             |
| uni5704    | 圄         |                                                                                             |
| uni5C3D    | 尽         |                                                                                             |
| uni5C5E    | 属         | Glyph partially based on the uni5C5E-TW glyph as it has elements of the unreleased JP glyph |
| uni5E2E    | 帮         |                                                                                             |
| uni60E7    | 惧         |                                                                                             |
| uni629B    | 抛         |                                                                                             |
| uni62BC    | 押         |                                                                                             |
| uni62C5    | 担         |                                                                                             |
| uni6491    | 撑         |                                                                                             |
| uni664B    | 晋         |                                                                                             |
| uni6715    | 朕         |                                                                                             |
| uni6CEA    | 泪         |                                                                                             |
| uni6E7F    | 湿         |                                                                                             |
| uni72B6    | 状         |                                                                                             |
| uni72EC    | 独         |                                                                                             |
| uni72ED    | 狭         |                                                                                             |
| uni732A    | 猪         | Glyph partially based on uniFA16-JP 猪                                                       |
| uni76D6    | 盖         |                                                                                             |
| uni76D7    | 盗         | Glyph partially based on uni76DC-JP 盜                                                       |
| uni788D    | 碍         |                                                                                             |
| uni78B1    | 碱         |                                                                                             |
| uni7B0B    | 笋         |                                                                                             |
| uni7B14    | 笔         |                                                                                             |
| uni808C    | 肌         |                                                                                             |
| uni809A    | 肚         |                                                                                             |
| uni809D    | 肝         |                                                                                             |
| uni80A4    | 肤         |                                                                                             |
| uni80A5    | 肥         |                                                                                             |
| uni80AF    | 肯         |                                                                                             |
| uni80C3    | 胃         |                                                                                             |
| uni80C6    | 胆         |                                                                                             |
| uni80CC    | 背         |                                                                                             |
| uni80DA    | 胚         |                                                                                             |
| uni80E1    | 胡         |                                                                                             |
| uni8102    | 脂         |                                                                                             |
| uni8106    | 脆         |                                                                                             |
| uni8109    | 脉         | Glyph partially based on the uni8109uE0101-JP variant glyph                                 |
| uni8131    | 脱         |                                                                                             |
| uni814A    | 腊         |                                                                                             |
| uni8179    | 腹         |                                                                                             |
| uni818A    | 膊         | Glyph partially based on the uni818AuE0101-JP variant glyph                                 |
| uni819C    | 膜         |                                                                                             |
| uni83B1    | 莱         |                                                                                             |
| uni867D    | 虽         |                                                                                             |
| uni8721    | 蜡         |                                                                                             |
| uni8D76    | 赶         |                                                                                             |
| uni9EA6    | 麦         |                                                                                             |
| uni9EC4    | 黄         |                                                                                             |
| uni9ED8    | 默         |                                                                                             |

### Glyphs modified

| Glyph name | Character | Notes                                                                                                                                                                                  |
| ---------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni4ED8    | 付         | Redesigned left 亻 radical to JP-style                                                                                                                                                  |
| uni4EDE    | 仞         | Redesigned left 亻 radical to JP-style                                                                                                                                                  |
| uni4EF6    | 件         | Redesigned left 亻 radical to JP-style                                                                                                                                                  |
| uni4F0F    | 伏         | Redesigned left 亻 radical to JP-style                                                                                                                                                  |
| uni4F70    | 佰         | Redesigned left 亻 radical to JP-style                                                                                                                                                  |
| uni4F73    | 佳         | Redesigned left 亻 radical to JP-style                                                                                                                                                  |
| uni4F8D    | 侍         | Redesigned left 亻 radical to JP-style                                                                                                                                                  |
| uni522E    | 刮         | Adjusted component proportions in ExtraLight to make the glyph more JP-like                                                                                                            |
| uni543B    | 吻         | Adjusted radical proportions in ExtraLight to allow more breathing room for component spacing                                                                                          |
| uni547C    | 呼         | Adjusted radical proportions in ExtraLight to allow more breathing room for component spacing                                                                                          |
| uni5589    | 喉         | Removed the nubbing in the top-right ユ component to make it consistent with other similar characters and to fix Adobe-Japan1 component inconsistency                                   |
| uni62BD    | 抽         | Adjusted radical proportions in ExtraLight (i.e. reverted left 扌 radical to the original shape of the CN glyph in ExtraLight to balance it with comparison to the new uni62BC 押 glyph) |
| uni6674    | 晴         | Adjusted the height of the top part in the right 青 component in ExtraLight                                                                                                             |
| uni7269    | 物         | Adjusted the shape of the first 丿 stroke in the right 勿 component in both masters to make it more consistent with Source Han Sans JP glyph design                                      |
| uni7334    | 猴         | Removed the nubbing in the top-right ユ component to make it consistent with other similar characters and to fix Adobe-Japan1 component inconsistency                                   |
| uni7406    | 理         | Adjusted radical proportions in ExtraLight to allow more breathing room for component spacing                                                                                          |

## 2026-04-12 *(v0.009)*
*This small update includes characters that belong to the 玉, 皿, 石, 竹(𥫗), 米, 罒, 羽 and 耒 radicals, that are in the [Educational 1 list in the Glyphs app](https://github.com/3type/glyphs-han), alongside two characters which have the 者 component. In addition, there are some adjustments to existing glyphs.*

### Glyphs added

| Glyph name | Character | Notes                                                                                                                                                                                       |
| ---------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni66D9    | 曙         | Glyph is based on the uni66D9uE0101-JP glyph.                                                                                                                                               |
| uni6E1A    | 渚         | Glyph is based on the uniFA46-JP glyph.                                                                                                                                                     |
| uni73BB    | 玻         |                                                                                                                                                                                             |
| uni73E0    | 珠         |                                                                                                                                                                                             |
| uni7406    | 理         |                                                                                                                                                                                             |
| uni745E    | 瑞         |                                                                                                                                                                                             |
| uni7532    | 甲         |                                                                                                                                                                                             |
| uni754C    | 界         |                                                                                                                                                                                             |
| uni7591    | 疑         |                                                                                                                                                                                             |
| uni76DB    | 盛         | Glyph is based on the uni76DBuE0101-JP glyph.                                                                                                                                               |
| uni76DF    | 盟         | Glyph is based on the uni76DFuE0101-JP glyph.                                                                                                                                               |
| uni7709    | 眉         |                                                                                                                                                                                             |
| uni7814    | 研         |                                                                                                                                                                                             |
| uni7834    | 破         |                                                                                                                                                                                             |
| uni7845    | 硅         |                                                                                                                                                                                             |
| uni785D    | 硝         | Glyph is based on the uni785DuE0101-JP glyph.                                                                                                                                               |
| uni78A7    | 碧         |                                                                                                                                                                                             |
| uni7981    | 禁         |                                                                                                                                                                                             |
| uni79D1    | 科         |                                                                                                                                                                                             |
| uni79DF    | 租         |                                                                                                                                                                                             |
| uni7A00    | 稀         |                                                                                                                                                                                             |
| uni7A46    | 穆         |                                                                                                                                                                                             |
| uni7A57    | 穗         |                                                                                                                                                                                             |
| uni7B26    | 符         |                                                                                                                                                                                             |
| uni7B49    | 等         |                                                                                                                                                                                             |
| uni7B4B    | 筋         |                                                                                                                                                                                             |
| uni7B52    | 筒         |                                                                                                                                                                                             |
| uni7B56    | 策         | Bottom component partially taken from a related uni8326-TW (茦) which has elements of the removed v1 uni8326-JP glyph, which in turn can be how the missing uni7B56-JP glyph might look like |
| uni7B97    | 算         |                                                                                                                                                                                             |
| uni7BB1    | 箱         |                                                                                                                                                                                             |
| uni7C4D    | 籍         | Glyph is based on the uni7C4DuE0101-JP glyph.                                                                                                                                               |
| uni7C89    | 粉         | Glyph is based on the uni7C89uE0101-JP glyph.                                                                                                                                               |
| uni7C97    | 粗         |                                                                                                                                                                                             |
| uni7CBE    | 精         | Glyph is based on the uniFA1D-JP glyph.                                                                                                                                                     |
| uni7CCA    | 糊         |                                                                                                                                                                                             |
| uni7CDF    | 糟         |                                                                                                                                                                                             |
| uni7F69    | 罩         |                                                                                                                                                                                             |
| uni7FFB    | 翻         | Glyph is based on the uni7FFBuE0101-JP glyph.                                                                                                                                               |
| uni8015    | 耕         | Glyph is based on the uni8015uE0101-JP glyph.                                                                                                                                               |
| uni8017    | 耗         | Glyph is based on the uni8017uE0101-JP glyph.                                                                                                                                               |
| uni82FB    | 苻         | The shapes of the 付 component is taken from the uni82FB-TW glyph which has elements of the unreleased JP glyph                                                                              |
| uni8DEB    | 跫         |                                                                                                                                                                                             |

### Glyphs modified

| Glyph name | Character | Notes                                                                     |
| ---------- | --------- | ------------------------------------------------------------------------- |
| uni4E4E    | 乎         | Adjusted design of the top bending 丿 stroke to be more JP-like              |
| uni67AF    | 枯         | Slightly adjusted spacing between the left 木 radical and the right 古 component in ExtraLight |
| uni6C68    | 汨         | Adjusted height of 日 component in ExtraLight                              |

## 2026-03-06 *(v0.008)*
*This update includes characters that belong to the 木, 水(氵), 火(灬), 犬(犭) and 牛 radicals, that are in the [Educational 1 list in the Glyphs app](https://github.com/3type/glyphs-han). In addition, there are some adjustments to existing glyphs.*

### Glyphs added

| Glyph name | Character | Notes                                                                                          |
| ---------- | --------- | ---------------------------------------------------------------------------------------------- |
| uni5496    | 咖         |                                                                                                |
| uni5549    | 啉         |                                                                                                |
| uni6749    | 杉         |                                                                                                |
| uni674F    | 杏         |                                                                                                |
| uni6750    | 材         |                                                                                                |
| uni675C    | 杜         |                                                                                                |
| uni675F    | 束         |                                                                                                |
| uni6770    | 杰         |                                                                                                |
| uni679A    | 枚         |                                                                                                |
| uni67AF    | 枯         |                                                                                                |
| uni67B6    | 架         |                                                                                                |
| uni67C4    | 柄         |                                                                                                |
| uni67CF    | 柏         |                                                                                                |
| uni67D3    | 染         |                                                                                                |
| uni67D4    | 柔         |                                                                                                |
| uni67F4    | 柴         |                                                                                                |
| uni6816    | 栖         |                                                                                                |
| uni682A    | 株         | Glyph is based on similar glyphs like "stock-han.circled" (CID 2063 in Source Han Sans v2.005) |
| uni6842    | 桂         |                                                                                                |
| uni6843    | 桃         |                                                                                                |
| uni6850    | 桐         |                                                                                                |
| uni6851    | 桑         |                                                                                                |
| uni6876    | 桶         |                                                                                                |
| uni6881    | 梁         |                                                                                                |
| uni68A2    | 梢         | Glyph is partially based on the uni68A2uE0101-JP glyph.                                        |
| uni68A8    | 梨         |                                                                                                |
| uni68B0    | 械         |                                                                                                |
| uni68C9    | 棉         |                                                                                                |
| uni68CB    | 棋         |                                                                                                |
| uni68DA    | 棚         | Glyph is based on the uni68DAuE0101-JP glyph.                                                  |
| uni68F5    | 棵         |                                                                                                |
| uni6905    | 椅         |                                                                                                |
| uni6A21    | 模         |                                                                                                |
| uni6B6A    | 歪         |                                                                                                |
| uni6C41    | 汁         |                                                                                                |
| uni6C57    | 汗         |                                                                                                |
| uni6C60    | 池         |                                                                                                |
| uni6C6A    | 汪         |                                                                                                |
| uni6C7D    | 汽         |                                                                                                |
| uni6C83    | 沃         |                                                                                                |
| uni6C88    | 沈         |                                                                                                |
| uni6C89    | 沉         |                                                                                                |
| uni6CAB    | 沫         |                                                                                                |
| uni6CB9    | 油         |                                                                                                |
| uni6CBE    | 沾         |                                                                                                |
| uni6CCA    | 泊         |                                                                                                |
| uni6CE2    | 波         |                                                                                                |
| uni6CE5    | 泥         |                                                                                                |
| uni6CF3    | 泳         |                                                                                                |
| uni6D01    | 洁         |                                                                                                |
| uni6D12    | 洒         |                                                                                                |
| uni6D1E    | 洞         |                                                                                                |
| uni6D25    | 津         |                                                                                                |
| uni6D2A    | 洪         |                                                                                                |
| uni6D32    | 洲         |                                                                                                |
| uni6D66    | 浦         |                                                                                                |
| uni6D88    | 消         | Glyph is partially based on the uni6D88uE0101-JP glyph.                                        |
| uni6D8C    | 涌         |                                                                                                |
| uni6DCB    | 淋         |                                                                                                |
| uni6DE1    | 淡         |                                                                                                |
| uni6DF9    | 淹         |                                                                                                |
| uni6E29    | 温         |                                                                                                |
| uni6E56    | 湖         |                                                                                                |
| uni6F02    | 漂         |                                                                                                |
| uni6F0F    | 漏         |                                                                                                |
| uni6F20    | 漠         |                                                                                                |
| uni6F2B    | 漫         |                                                                                                |
| uni6F6D    | 潭         |                                                                                                |
| uni6F6E    | 潮         | Glyph is based on the u2F90F-JP glyph                                                          |
| uni7076    | 灶         |                                                                                                |
| uni70B8    | 炸         |                                                                                                |
| uni70D8    | 烘         |                                                                                                |
| uni714C    | 煌         |                                                                                                |
| uni7159    | 煙         | Glyph is based on the uni7159uE0101-JP glyph.                                                  |
| uni7164    | 煤         |                                                                                                |
| uni7167    | 照         |                                                                                                |
| uni716E    | 煮         | Glyph is based on the uniFA48-JP glyph                                                         |
| uni71D5    | 燕         |                                                                                                |
| uni71E5    | 燥         |                                                                                                |
| uni723D    | 爽         |                                                                                                |
| uni7261    | 牡         |                                                                                                |
| uni7267    | 牧         |                                                                                                |
| uni7272    | 牲         |                                                                                                |
| uni7281    | 犁         |                                                                                                |
| uni72AC    | 犬         |                                                                                                |
| uni72AF    | 犯         |                                                                                                |
| uni72C0    | 狀         |                                                                                                |
| uni72C2    | 狂         |                                                                                                |
| uni7334    | 猴         |                                                                                                |
| uni7345    | 獅         |                                                                                                |

### Glyphs modified

| Glyph name | Character | Notes                                                                                                      |
| ---------- | --------- | ---------------------------------------------------------------------------------------------------------- |
| uni5236    | 制         | Adjusted the angle of the first 丿 stroke in the left component in ExtraLight so it's more consistent with similar JP glyphs (like those with the 牛 components) in Source Han Sans |
| uni63F4    | 援         | Made rightmost stroke of 爫 in ExtraLight a little less thick for better stem width consistency |
| uni6628    | 昨         | Adjusted right 乍 component for better proportion in Heavy |
| uni6696    | 暖         | Made rightmost stroke of 爫 in ExtraLight a little less thick for better stem width consistency |
| uni671F    | 期         | Adjusted bottom strokes of the 八 and 月 components so the intermediate weights do not look weird with them touching each other *(which may be why the CN glyph was chosen in the first place for Source Han Sans)* |
| uni7269    | 物         | Adjusted 勿 component for better proportion in Heavy |

## 2026-01-12 *(v0.007)*

*This is a very minor update.*

### Glyphs added

| Glyph name | Character | Notes |
| ---------- | --------- | ----- |
| uni6B62    | 止         |  |
| uni6B64    | 此         |  |
| uni7389    | 玉         |  |
| uni7684    | 的         | Glyph is based on the uni7684uE0101-JP glyph. Added because there is a stiff drop stroke in the right 勺 component in Heavy, that CN design usually has. |
| uni7B51    | 筑         | Glyph is based on the uni7B51uE0101-JP glyph. |

### Glyphs modified

| Glyph name | Character | Reason |
| ---------- | --------- | ------ |
| uni79CB    | 秋         | No visual change to the glyph, only optimised the number of nodes in the 火 component to remove an erroneous middle node at the top (which is for some reason a relic of the Source Han Sans internal smart component system when originally developed) |


## 2025-12-12 *(v0.006)*

*This update includes characters that belong to the 手 and 日 radicals, that are in the [Educational 1 list in the Glyphs app](https://github.com/3type/glyphs-han). In addition, there are some adjustments to existing glyphs.*

### Glyphs added

| Glyph name | Character |
| ---------- | --------- |
| uni624E | 扎 |
| uni6263 | 扣 |
| uni626F | 扯 |
| uni6276 | 扶 |
| uni6280 | 技 |
| uni6292 | 抒 |
| uni6296 | 抖 |
| uni62AB | 披 |
| uni62BD | 抽 |
| uni62CD | 拍 |
| uni62D3 | 拓 |
| uni62D6 | 拖 |
| uni62DB | 招 |
| uni62EC | 括 |
| uni62FC | 拼 |
| uni6301 | 持 |
| uni6302 | 挂 |
| uni6307 | 指 |
| uni633D | 挽 |
| uni6349 | 捉 |
| uni634F | 捏 |
| uni6355 | 捕 |
| uni636E | 据 |
| uni6388 | 授 |
| uni6389 | 掉 |
| uni638C | 掌 |
| uni63A9 | 掩 |
| uni63AA | 措 |
| uni63CF | 描 |
| uni63D0 | 提 |
| uni63F4 | 援 |
| uni640F | 搏 |
| uni6478 | 摸 |
| uni6492 | 撒 |
| uni64CD | 操 |
| uni653F | 政 |
| uni6597 | 斗 |
| uni6599 | 料 |
| uni65E6 | 旦 |
| uni65E8 | 旨 |
| uni65FA | 旺 |
| uni6620 | 映 |
| uni6628 | 昨 |
| uni662D | 昭 |
| uni6652 | 晒 |
| uni6674 | 晴 |
| uni667A | 智 |
| uni6691 | 暑 |
| uni6696 | 暖 |
| uni66B4 | 暴 |
| uni66FF | 替 |
| uni670D | 服 |
| uni671F | 期 |
| uni6731 | 朱 |

### Glyphs modified

| Glyph name | Character | Reason |
| ---------- | --------- | ------ |
| uni4F60 | 你 | Slight adjustment of glyph in Heavy and also the outlines are updated to v2.005 sources |
| uni4FC4 | 俄 | Proportion adjustment of the right 我 component in ExtraLight |
| uni5208 | 刈 | Proportion adjustment of the right 刂 component |
| uni522B | 别 | Proportion adjustment of the right 刂 component |
| uni5821 | 堡 | Extremely minor adjustment to ExtraLight: changed vertical stroke stem to 30 for consistency instead of 31 in top-right 呆 component (which is a CN glyph issue) |
| uni602A | 怪 | Proportion adjustment of the right 圣 component
| uni60DC | 惜 | Proportion adjustment of the right 昔 component
| uni627E | 找 | Changed left 扌 radical to a proper JP-design |

## 2025-11-09 *(v0.005)*

*This update includes several characters, mostly from 土 to 戈 (which also includes 尸, 山 (radical placed on top), 彳, 心 (忄)) that are in the [Educational 1 list in the Glyphs app](https://github.com/3type/glyphs-han) and some extras, like characters that covers the 酉 component.*

### Glyphs added

| Glyph name | Character |
| ---------- | --------- |
| uni4E8B | 事 |
| uni4F53 | 体 |
| uni51A0 | 冠 |
| uni5398 | 厘 |
| uni5740 | 址 |
| uni5761 | 坡 |
| uni578B | 型 |
| uni57CB | 埋 |
| uni57CE | 城 |
| uni57DF | 域 |
| uni5802 | 堂 |
| uni5821 | 堡 |
| uni5824 | 堤 |
| uni5893 | 墓 |
| uni58FD | 壽 |
| uni590F | 夏 |
| uni5967 | 奧 |
| uni5C01 | 封 |
| uni5C0A | 尊 |
| uni5C3C | 尼 |
| uni5C3E | 尾 |
| uni5C3F | 尿 |
| uni5C65 | 履 |
| uni5CA9 | 岩 |
| uni5CB8 | 岸 |
| uni5D29 | 崩 |
| uni5DDE | 州 |
| uni5DE6 | 左 |
| uni5DF4 | 巴 |
| uni5E06 | 帆 |
| uni5E0C | 希 |
| uni5E15 | 帕 |
| uni5E38 | 常 |
| uni5E45 | 幅 |
| uni5F04 | 弄 |
| uni5F62 | 形 |
| uni5F69 | 彩 |
| uni5F7C | 彼 |
| uni5F81 | 征 |
| uni5F85 | 待 |
| uni5F92 | 徒 |
| uni5F97 | 得 |
| uni6015 | 怕 |
| uni6027 | 性 |
| uni602A | 怪 |
| uni6052 | 恒 |
| uni606D | 恭 |
| uni60D1 | 惑 |
| uni60DC | 惜 |
| uni60F9 | 惹 |
| uni611A | 愚 |
| uni6155 | 慕 |
| uni61A4 | 憤 |
| uni61C2 | 懂 |
| uni6208 | 戈 |
| uni6216 | 或 |
| uni6234 | 戴 |
| uni9152 | 酒 |
| uni9177 | 酷 |

### Glyphs modified

| Glyph name | Character | Reason |
| ---------- | --------- | ------ |
| uni6709    | 有        | The shapes of the Heavy weight is now based on uni5187-CN 冇 which in turn could possibly be based on the unreleased uni6709-JP glyph. |

## 2025-10-21 *(v0.004)*

*This update mostly includes characters with the 口 radical that are in the [Educational 1 list in the Glyphs app](https://github.com/3type/glyphs-han) and some extras.*

### Glyphs added

| Glyph name | Character |
| ---------- | --------- |
| uni53D4    | 叔         |
| uni53D7    | 受         |
| uni53E5    | 句         |
| uni53EE    | 叮         |
| uni53F8    | 司         |
| uni5401    | 吁         |
| uni5404    | 各         |
| uni540A    | 吊         |
| uni5410    | 吐         |
| uni5426    | 否         |
| uni543B    | 吻         |
| uni543E    | 吾         |
| uni5446    | 呆         |
| uni544A    | 告         |
| uni5462    | 呢         |
| uni5473    | 味         |
| uni5475    | 呵         |
| uni547C    | 呼         |
| uni5495    | 咕         |
| uni54B1    | 咱         |
| uni54C1    | 品         |
| uni54C4    | 哄         |
| uni54C7    | 哇         |
| uni54CE    | 哎         |
| uni54E6    | 哦         |
| uni54E9    | 哩         |
| uni5531    | 唱         |
| uni554A    | 啊         |
| uni5587    | 喇         |
| uni5589    | 喉         |
| uni558A    | 喊         |
| uni5598    | 喘         |
| uni55C5    | 嗅         |
| uni55D3    | 嗓         |
| uni563B    | 嘻         |
| uni563F    | 嘿         |
| uni566A    | 噪         |
| uni60E0    | 惠         |
| uni672D    | 札         |
| uni9996    | 首         |

### Glyphs modified
| Glyph name        | Character | Reason |
| ----------------- | --------- | ------ |
| uni4F73 | 佳 | Slight proportion adjustment on the 圭 component in Heavy |
| uni5021 | 倡 | Proportion adjustment on the 昌 component in Heavy |

## 2025-10-12 *(v0.003)*

### Glyphs added

| Glyph name        | Character |
| ----------------- | --------- |
| uni5195 | 冕 |
| uni5197 | 冗 |
| uni51B0 | 冰 |
| uni520A | 刊 |
| uni5211 | 刑 |
| uni5212 | 划 |
| uni522E | 刮 |
| uni524A | 削 |
| uni5269 | 剩 |
| uni526F | 副 |
| uni52D2 | 勒 |
| uni5347 | 升 |
| uni535C | 卜 |
| uni5360 | 占 |
| uni82C5 | 苅 |

## 2025-09-22 *(v0.002)*

*This update includes characters that are in the [Educational Basic list in the Glyphs app](https://github.com/3type/glyphs-han) (for which I consider urgently needed characters), characters with the 亻 radical that are found in commonly used Traditional Chinese character lists, and some miscellaneous characters. Most of the sources uploaded in this update are now based on the v2.005 version of Source Han Sans.*

### Glyphs added
| Glyph name        | Character | Version based on |
| ----------------- | --------- | ---------------- |
| uni4E07 | 万 | v2.005 |
| uni4E5E | 乞 | v2.004 |
| uni4E69 | 乩 | v2.005 |
| uni4E71 | 乱 | v2.005 |
| uni4E88 | 予 | v2.005 |
| uni4ED6 | 他 | v2.005 |
| uni4ED7 | 仗 | v2.005 |
| uni4ED8 | 付 | v2.005 |
| uni4EDE | 仞 | v2.005 |
| uni4EDF | 仟 | v2.005 |
| uni4EF6 | 件 | v2.005 |
| uni4F0F | 伏 | v2.005 |
| uni4F10 | 伐 | v2.005 |
| uni4F2F | 伯 | v2.005 |
| uni4F43 | 佃 | v2.005 |
| uni4F70 | 佰 | v2.005 |
| uni4F73 | 佳 | v2.005 |
| uni4F7B | 佻 | v2.005 |
| uni4F8D | 侍 | v2.005 |
| uni4F91 | 侑 | v2.005 |
| uni4F9B | 供 | v2.005 |
| uni4FC3 | 促 | v2.005 |
| uni4FC4 | 俄 | v2.005 |
| uni4FCE | 俎 | v2.005 |
| uni4FD0 | 俐 | v2.005 |
| uni4FD1 | 俑 | v2.005 |
| uni4FDD | 保 | v2.005 |
| uni4FF1 | 俱 | v2.005 |
| uni501A | 倚 | v2.005 |
| uni5021 | 倡 | v2.005 |
| uni5028 | 倨 | v2.005 |
| uni5047 | 假 | v2.005 |
| uni5085 | 傅 | v2.005 |
| uni50F5 | 僵 | v2.005 |
| uni5146 | 兆 | v2.005 |
| uni514B | 克 | v2.005 |
| uni5176 | 其 | v2.005 |
| uni517C | 兼 | v2.005 |
| uni51E1 | 凡 | v2.004 |
| uni53CB | 友 | v2.004 |
| uni53CC | 双 | v2.005 |
| uni5403 | 吃 | v2.005 |
| uni548C | 和 | v2.005 |
| uni54ED | 哭 | v2.005 |
| uni56FD | 国 | v2.005 |
| uni5718 | 團 | v2.004 |
| uni5730 | 地 | v2.005 |
| uni5750 | 坐 | v2.005 |
| uni5947 | 奇 | v2.005 |
| uni5C3A | 尺 | v2.005 |
| uni5FD0 | 忐 | v2.004 |
| uni6210 | 成 | v2.005 |
| uni624B | 手 | v2.005 |
| uni627E | 找 | v2.005 |
| uni65E9 | 早 | v2.005 |
| uni661F | 星 | v2.005 |
| uni662F | 是 | v2.005 |
| uni670B | 朋 | v2.005 |
| uni6797 | 林 | v2.005 |
| uni6B63 | 正 | v2.005 |
| uni6C14 | 气 | v2.005 |
| uni6C38 | 永 | v2.004 |
| uni6CB3 | 河 | v2.005 |
| uni6D17 | 洗 | v2.005 |
| uni6D3B | 活 | v2.004 |
| uni6D69 | 浩 | v2.004 |
| uni70B9 | 点 | v2.005 |
| uni725B | 牛 | v2.005 |
| uni72D7 | 狗 | v2.005 |
| uni732B | 猫 | v2.005 |
| uni767D | 白 | v2.005 |
| uni76AE | 皮 | v2.005 |
| uni76EE | 目 | v2.005 |
| uni77E5 | 知 | v2.005 |
| uni79CD | 种 | v2.004 |
| uni7FBD | 羽 | v2.005 |
| uni8033 | 耳 | v2.005 |
| uni820C | 舌 | v2.005 |
| uni8349 | 草 | v2.005 |
| uni8DD1 | 跑 | v2.005 |
| uni8DF3 | 跳 | v2.005 |
| uni90A3 | 那 | v2.005 |
| uni90FD | 都 | v2.005 |
| uni91CC | 里 | v2.005 |
| uni96E8 | 雨 | v2.005 |
| uni9752 | 青 | v2.005 |
| uni9762 | 面 | v2.005 |

### Glyphs modified
| Glyph name        | Character | Reason |
| ----------------- | --------- | ------ |
| uni76AE | 皮 | Wrong design choice for 又 in 皮 component (since even the JP glyphs have the closed loop form) |

### Glyphs removed
| Glyph name        | Character | Reason |
| ----------------- | --------- | ------ |
| uni553E | 唾 | Source Han Sans v2.005 now includes uni553E-JP, so this is made redundant |

## 2024-02-24 *(consider this v0.001)*

### Glyphs added
| Glyph name        | Character | 
| ----------------- | --------- |
| uni4F5C | 作 |
| uni51E6 | 処 |
| uni5427 | 吧 |
| uni5FEB | 快 |
| uni628A | 把 |
| uni64AD | 播 |
| uni6C5F | 江 |
| uni7247 | 片 |
| uni800C | 而 |
| uni8010 | 耐 |

## 2024-01-09

### Glyphs added
| Glyph name        | Character | 
| ----------------- | --------- |
| uni4E08 | 丈 |
| uni4E0D | 不 |
| uni4E14 | 且 |
| uni4E15 | 丕 |
| uni4E3B | 主 |
| uni4E4D | 乍 |
| uni4E4E | 乎 |
| uni4EE3 | 代 |
| uni4F60 | 你 |
| uni5208 | 刈 |
| uni522B | 别 |
| uni5236 | 制 |
| uni524D | 前 |
| uni5357 | 南 |
| uni5514 | 唔 |
| uni553E | 唾 |
| uni5F00 | 开 |
| uni5FC5 | 必 |
| uni601D | 思 |
| uni609F | 悟 |
| uni60C5 | 情 |
| uni60F3 | 想 |
| uni6211 | 我 |
| uni6709 | 有 |
| uni675E | 杞 |
| uni6C68 | 汨 |
| uni6C9B | 沛 |
| uni706F | 灯 |
| uni7269 | 物 |
| uni72D9 | 狙 |
| uni76AE | 皮 |
| uni79CB | 秋 |
| uni914D | 配 |
| uni9175 | 酵 |
| uni9633 | 阳 |
| uni9634 | 阴 |
| uni9ED1 | 黑 |