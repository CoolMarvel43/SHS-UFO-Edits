# Changelog for All Traditional Sans

## 2026-12-31 *(v0.010a)*

*Very minor update to uni7E1D\.MN 縝 to fix ExtraLight stem width consistency as a result of using CN/HK-based shapes which might not have the same glyph quality as Adobe-designed JP glyphs. Due to the nature of the update, there is no change to the version number.*

### Glyphs modified

| Glyph name        | Character | Notes                                                                                                                   |
| ----------------- | --------- | ----------------------------------------------------------------------------------------------------------------------- |
| uni7E1D\.MN | 縝 | Adjusted stem width of one of the vertical strokes of the right 真 component in ExtraLight to make it 30 units instead of 32 (which Adobe-designed JP glyphs do not have). |


## 2026-12-27 *(v0.010)*

*This update adds characters in the jf7000 Naming character set which do not have a JP glyph, in both Classic and Modern forms. It also includes full Big5/HKSCS support for characters with the 食 radical, and initial Big5 L2/HKSCS support for the 糹 radical. Plus some miscellaneous additions and refinements.*

*However, at the same time, hundreds of characters have been moved to Design Fix repository, some of them renamed. The reason is because several glyphs are just simple bug fixes or proportion adjustments which can qualify for the mainline Source Han Sans font. The removed glyphs will indicate which characters are affected and their new glyph names (usually the target region suffix, e.g., .CN, .TW, .HK). Moving these glyphs was not an easy decision because of the different design policies between this repository and Adobe's.*

### Glyphs added

| Glyph name         | Character | Notes                                                                                                                                   |
| ------------------ | --------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| uni36AC            | 㚬         | Part of jf7000 Naming                                                                                                                   |
| uni36AC.inherited  | 㚬         | Part of jf7000 Naming, TW/Inherited variant with 勻 component                                                                            |
| uni36C4            | 㛄         | Part of jf7000 Naming                                                                                                                   |
| uni36E2            | 㛢         | Part of jf7000 Naming                                                                                                                   |
| uni3DCD            | 㷍         | Part of jf7000 Naming                                                                                                                   |
| uni3F08            | 㼈         | Part of jf7000 Naming                                                                                                                   |
| uni4552            | 䕒         | Part of jf7000 Naming                                                                                                                   |
| uni4552.inherited  | 䕒         | Part of jf7000 Naming, TW/Inherited variant with the split 艹 radical                                                                    |
| uni4B2C            | 䬬         | Uncommon HKSCS character                                                                                                                |
| uni4B2C.MN         | 䬬         | Uncommon HKSCS character, modern variant                                                                                                |
| uni4B37            | 䬷         | Uncommon HKSCS character                                                                                                                |
| uni4B37.MN         | 䬷         | Uncommon HKSCS character, modern variant                                                                                                |
| uni4DBF            | 䶿         | Uncommon HKSCS character                                                                                                                |
| uni4DBF.MN         | 䶿         | Uncommon HKSCS character, modern variant                                                                                                |
| uni4E3A.JP         | 为         | IPA Extended JP glyph form even though it did not appear in v1 Sans/Serif, also seen in Inherited forms                                 |
| uni4EB7            | 亷         | Part of jf7000 Naming                                                                                                                   |
| uni59A1            | 妡         | Part of jf7000 Naming                                                                                                                   |
| uni59A6            | 妦         | Part of jf7000 Naming                                                                                                                   |
| uni59A6.MN         | 妦         | Part of jf7000 Naming, modern variant                                                                                                   |
| uni59C8.MN         | 姈         | Part of jf7000 Naming, modern variant                                                                                                   |
| uni59CE            | 姎         | Part of jf7000 Naming                                                                                                                   |
| uni59F3            | 姳         | Part of jf7000 Naming                                                                                                                   |
| uni5A33            | 娳         | Part of jf7000 Naming                                                                                                                   |
| uni5A38            | 娸         | Part of jf7000 Naming                                                                                                                   |
| uni5A4D            | 婍         | Part of jf7000 Naming                                                                                                                   |
| uni5A57            | 婗         | Part of jf7000 Naming                                                                                                                   |
| uni5A81            | 媁         | Part of jf7000 Naming                                                                                                                   |
| uni5A81.inherited  | 媁         | Part of jf7000 Naming, modern/Inherited variant                                                                                         |
| uni5A83            | 媃         | Part of jf7000 Naming                                                                                                                   |
| uni5AAE            | 媮         | Part of jf7000 Naming, Source Separation Rule character                                                                                 |
| uni5ABA            | 媺         | Part of jf7000 Naming                                                                                                                   |
| uni5ABA.CL1        | 媺         | Part of jf7000 Naming, another Classic variant                                                                                          |
| uni5AC3            | 嫃         | Part of jf7000 Naming                                                                                                                   |
| uni5AC3.MN         | 嫃         | Part of jf7000 Naming, modern variant                                                                                                   |
| uni5AD5            | 嫕         | Part of jf7000 Naming                                                                                                                   |
| uni5B03            | 嬃         | Part of jf7000 Naming                                                                                                                   |
| uni5B11            | 嬑         | Part of jf7000 Naming                                                                                                                   |
| uni5B11.CL1        | 嬑         | Part of jf7000 Naming, another Classic/Inherited variant                                                                                |
| uni5B23            | 嬣         | Part of jf7000 Naming                                                                                                                   |
| uni5B2B            | 嬫         | Part of jf7000 Naming                                                                                                                   |
| uni5B46            | 孆         | Part of jf7000 Naming                                                                                                                   |
| uni5B4D            | 孍         | Part of jf7000 Naming                                                                                                                   |
| uni5C1B            | 尛         | Part of jf7000 Naming                                                                                                                   |
| uni5C8D            | 岍         | Part of jf7000 Naming                                                                                                                   |
| uni5C8D.MN         | 岍         | Part of jf7000 Naming, modern variant. Also follows the JP glyph as seen in v1 Serif.                                                   |
| uni5D21            | 崡         | Part of jf7000 Naming                                                                                                                   |
| uni5D21.MN2        | 崡         | Part of jf7000 Naming, modern variant                                                                                                   |
| uni5E92            | 庒         | Part of jf7000 Naming                                                                                                                   |
| uni60EA            | 惪         | Part of jf7000 Naming, Source Separation Rule character                                                                                 |
| uni6181            | 憁         | Uncommon HKSCS character, made 悤 component more suitable for Chinese use                                                                |
| uni66CC            | 曌         | Adjusted Chiukong Gothic glyph                                                                                                          |
| uni66CC.inherited  | 曌         | Adjusted Chiukong Gothic glyph and changed the top 明 component to Inherited forms                                                       |
| uni68AC            | 梬         | Uncommon Big5 L2 character                                                                                                              |
| uni6932            | 椲         | Part of jf7000 Naming                                                                                                                   |
| uni6932.inherited  | 椲         | Part of jf7000 Naming, modern/Inherited variant                                                                                         |
| uni695F            | 楟         | Part of jf7000 Naming                                                                                                                   |
| uni69FA            | 槺         | Part of jf7000 Naming                                                                                                                   |
| uni6A2C            | 樬         | Uncommon HKSCS character, made 悤 component more suitable for Chinese use                                                                |
| uni6D84            | 涄         | Uncommon Big5 L2 character                                                                                                              |
| uni6DB5.MN2        | 涵         | Part of jf7000 Base, modern variant                                                                                                     |
| uni6EA6            | 溦         | Part of jf7000 Naming                                                                                                                   |
| uni6EA6.CL1        | 溦         | Part of jf7000 Naming, another Classic variant                                                                                          |
| uni6F63            | 潣         | Part of jf7000 Naming                                                                                                                   |
| uni7255            | 牕         | Uncommon HKSCS character, made 悤 component more suitable for Chinese use                                                                |
| uni73B4            | 玴         | Part of jf7000 Naming                                                                                                                   |
| uni73B6            | 玶         | Part of jf7000 Naming                                                                                                                   |
| uni73F3            | 珳         | Part of jf7000 Naming                                                                                                                   |
| uni74B8            | 璸         | Part of jf7000 Naming                                                                                                                   |
| uni74C5            | 瓅         | Part of jf7000 Naming                                                                                                                   |
| uni78D8            | 磘         | Part of jf7000 Naming                                                                                                                   |
| uni795C.MN2        | 祜         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni7991.MN2        | 禑         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni7994.MN2        | 禔         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni7ABB            | 窻         | Uncommon HKSCS character, made 悤 component more suitable for Chinese use                                                                |
| uni7B2D.MN         | 笭         | Part of jf7000 Naming, modern variant                                                                                                   |
| uni7C42.MN         | 籂         | Uncommon HKSCS character, modern variant                                                                                                |
| uni7CFC            | 糼         | Uncommon HKSCS character                                                                                                                |
| uni7CFD            | 糽         | Uncommon Big5 L2 character                                                                                                              |
| uni7D01            | 紁         | Uncommon Big5 L2 character (⿰糸叉)                                                                                                        |
| uni7D01.JP         | 紁         | Uncommon Big5 L2 character, follows v1 JP Serif form (⿰糸义)                                                                              |
| uni7D01.MN         | 紁         | Uncommon Big5 L2 character, modern variant (⿰糸义)                                                                                        |
| uni7D0C            | 紌         | Uncommon Big5 L2 character                                                                                                              |
| uni7D0E            | 紎         | Uncommon Big5 L2 character                                                                                                              |
| uni7D1F            | 紟         | Uncommon Big5 L2 character                                                                                                              |
| uni7D28            | 紨         | Uncommon Big5 L2 character                                                                                                              |
| uni7D36            | 紶         | Uncommon Big5 L2 character                                                                                                              |
| uni7E4C            | 繌         | Uncommon Big5 L2 character                                                                                                              |
| uni7FFE            | 翾         | Part of jf7000 Naming, standardised the left 睘 component                                                                                |
| uni7FFE.MN2        | 翾         | Part of jf7000 Naming, standardised the left 睘 component, modern variant                                                                |
| uni8232.MN         | 舲         | Part of jf7000 Naming, modern variant                                                                                                   |
| uni82F1.inherited  | 英         | Split the 艹 radical; the glyph is based on the uni82F1 glyph in the Missing JP Glyphs repository                                        |
| uni837A            | 荺         | Part of jf7000 Naming                                                                                                                   |
| uni837A.CL1        | 荺         | Part of jf7000 Naming, split 艹 radical                                                                                                  |
| uni837A.CL2        | 荺         | Part of jf7000 Naming, another Classic variant where the bottom right 勻 component is the TW/Inherited form but the 艹 radical is unsplit |
| uni8432            | 萲         | Part of jf7000 Naming                                                                                                                   |
| uni8432.inherited  | 萲         | Part of jf7000 Naming, Inherited variant with the split 艹 radical                                                                       |
| uni8565            | 蕥         | Part of jf7000 Naming                                                                                                                   |
| uni8565.inherited  | 蕥         | Part of jf7000 Naming, Inherited variant with the split 艹 radical                                                                       |
| uni85B3            | 薳         | Part of jf7000 Naming                                                                                                                   |
| uni85B3.MN         | 薳         | Part of jf7000 Naming, modern variant                                                                                                   |
| uni85B3.MN3        | 薳         | Part of jf7000 Naming, another modern or standard Inherited Glyphs variant                                                              |
| uni85B3.inherited2 | 薳         | Part of jf7000 Naming, just with the split 艹 radical (variant Inherited Glyphs variant)                                                 |
| uni8B1A.MN         | 謚         | Part of jf7000 Naming                                                                                                                   |
| uni8FB3            | 辳         | Part of jf7000 Naming                                                                                                                   |
| uni98E3.MN         | 飣         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni98E5.MN         | 飥         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni98E6.MN         | 飦         | Uncommon HKSCS character, modern variant                                                                                                |
| uni98EC            | 飬         | Uncommon HKSCS character                                                                                                                |
| uni98EC.MN         | 飬         | Uncommon HKSCS character, modern variant                                                                                                |
| uni98F5            | 飵         | Uncommon HKSCS character                                                                                                                |
| uni98F5.MN         | 飵         | Uncommon HKSCS character, modern variant                                                                                                |
| uni98F6.MN         | 飶         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni98F9            | 飹         | Uncommon Big5 L2 character                                                                                                              |
| uni98F9.MN         | 飹         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni98FA            | 飺         | Uncommon Big5 L2 character                                                                                                              |
| uni9900            | 餀         | Uncommon Big5 L2 character                                                                                                              |
| uni9900.MN         | 餀         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9900.MN3        | 餀         | Uncommon Big5 L2 character, modern variant with the split 艹 radical                                                                     |
| uni9900.inherited  | 餀         | Uncommon Big5 L2 character, Inherited Glyphs variant with the split 艹 radical                                                           |
| uni9902.MN         | 餂         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9902.MN3        | 餂         | Uncommon Big5 L2 character, modern variant closer to Taiwan forms                                                                       |
| uni9902.inherited  | 餂         | Uncommon Big5 L2 character, Inherited variant                                                                                           |
| uni9907.MN         | 餇         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9908.MN         | 餈         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni990E            | 餎         | Uncommon HKSCS character                                                                                                                |
| uni990E.MN         | 餎         | Uncommon HKSCS character, modern variant                                                                                                |
| uni9914.MN         | 餔         | Part of jf7000 Taiwan, modern variant                                                                                                   |
| uni9915.MN         | 餕         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9916.MN         | 餖         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9917.MN         | 餗         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9919            | 餙         | Uncommon HKSCS character                                                                                                                |
| uni9919.MN         | 餙         | Uncommon HKSCS character, modern variant                                                                                                |
| uni991C.MN         | 餜         | Uncommon HKSCS character, modern variant                                                                                                |
| uni991F.MN         | 餟         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9924.MN         | 餤         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9925            | 餥         | Uncommon Big5 L2 character                                                                                                              |
| uni9927.MN         | 餧         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9929            | 餩         | Uncommon Big5 L2 character                                                                                                              |
| uni9929.MN         | 餩         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9929.inherited  | 餩         | Uncommon Big5 L2 character, Inherited variant (also follows the v1 JP glyph in Serif)                                                   |
| uni992A.MN         | 餪         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni992B.MN         | 餫         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni992D            | 餭         | Uncommon Big5 L2 character                                                                                                              |
| uni992D.MN         | 餭         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni992F            | 餯         | Uncommon Big5 L2 character                                                                                                              |
| uni992F.MN         | 餯         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9930.MN         | 餰         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9931.MN         | 餱         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9932.MN         | 餲         | Part of jf7000 Taiwan                                                                                                                   |
| uni9932.MN3        | 餲         | Part of jf7000 Taiwan, MN3 variant where 曷 follows more closely to Taiwan forms                                                         |
| uni9939.MN         | 餹         | Uncommon HKSCS character, modern variant                                                                                                |
| uni993A.MN         | 餺         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni993A.MN3        | 餺         | Uncommon Big5 L2 character, modern variant closer to Taiwan forms                                                                       |
| uni993B.MN         | 餻         | Uncommon HKSCS character, modern variant                                                                                                |
| uni9940.MN         | 饀         | Uncommon HKSCS character, modern variant                                                                                                |
| uni9941.MN         | 饁         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9947.MN         | 饇         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9947.MN3        | 饇         | Uncommon Big5 L2 character, modern variant closer to Taiwan forms                                                                       |
| uni9947.inherited  | 饇         | Uncommon Big5 L2 character, Inherited variant                                                                                           |
| uni994D.MN1        | 饍         | Uncommon HKSCS character, modern variant                                                                                                |
| uni994D.MN2        | 饍         | Uncommon HKSCS character, another modern variant with the 善 component following TW forms                                                |
| uni994E.MN         | 饎         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9950.MN         | 饐         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9953            | 饓         | Uncommon Big5 L2 character                                                                                                              |
| uni9953.MN         | 饓         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9956            | 饖         | Uncommon Big5 L2 character                                                                                                              |
| uni9956.MN         | 饖         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9958.MN         | 饘         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9959.MN         | 饙         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni995B.MN         | 饛         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni995B.MN3        | 饛         | Uncommon Big5 L2 character, modern variant with the split 艹 radical                                                                     |
| uni995B.inherited  | 饛         | Uncommon Big5 L2 character, Inherited Glyphs variant with the split 艹 radical                                                           |
| uni995D            | 饝         | Uncommon HKSCS character                                                                                                                |
| uni995D.MN         | 饝         | Uncommon HKSCS character, modern variant                                                                                                |
| uni995F.MN         | 饟         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9961            | 饡         | Uncommon Big5 L2 character                                                                                                              |
| uni9961.MN         | 饡         | Uncommon Big5 L2 character, modern variant                                                                                              |
| uni9F62.MN         | 齢         | Japanese Shinjitai character, modern variant                                                                                            |
| u26083             | 𦂃        | Uncommon HKSCS character                                                                                                                |
| u28956             | 𨥖        | Uncommon HKSCS character                                                                                                                |
| u29720             | 𩜠        | Uncommon HKSCS character                                                                                                                |
| u29720.MN          | 𩜠        | Uncommon HKSCS character, modern variant                                                                                                |
| u29732             | 𩜲        | Uncommon HKSCS character                                                                                                                |
| u29732.MN          | 𩜲        | Uncommon HKSCS character, modern variant                                                                                                |
| u297D4             | 𩟔        | Uncommon HKSCS character                                                                                                                |
| u297D4.MN          | 𩟔        | Uncommon HKSCS character, modern variant                                                                                                |
| u29A28             | 𩨨        | Uncommon HKSCS character                                                                                                                |
| u29A4D             | 𩩍        | Uncommon HKSCS character                                                                                                                |
| u2A736             | 𪜶        | Part of jf7000 Taiwan, also added in Source Han Sans v2.005.                                                                            |

### Glyphs modified

| Glyph name        | Character | Notes                                                                                                                   |
| ----------------- | --------- | ----------------------------------------------------------------------------------------------------------------------- |
| uni4E3D.inherited | 丽         | Optically adjusted glyph design                                                                                         |
| uni4F41           | 佁         | Redesigned left 亻 radical to JP-style                                                                                   |
| uni4FEC           | 俬         | Redesigned left 亻 radical to JP-style in ExtraLight                                                                     |
| uni54B4.MN        | 咴         | Adjusted balance of the 𠂇 component                                                                                    |
| uni69A3           | 榣         | Redesigned glyph to make it more JP-like                                                                                |
| uni713F           | 焿         | Adjusted the balance of the right 庚 component                                                                           |
| uni8054           | 联         | Adjusted the right 关 component                                                                                          |
| uni82A1.MN3       | 芡         | Adjusted the design of the top split 艹 radical                                                                          |
| uni82A1.inherited | 芡         | Adjusted the design of the top split 艹 radical                                                                          |
| uni833F.CL1       | 茿         | Adjusted the design of the top split 艹 radical                                                                          |
| uni833F.CL2       | 茿         | Adjusted the design of the top split 艹 radical                                                                          |
| uni83C1.inherited | 菁         | Adjusted the design of the top split 艹 radical                                                                          |
| uni83E9.inherited | 菩         | Adjusted the design of the top split 艹 radical                                                                          |
| uni8423.inherited | 萣         | Adjusted the design of the top split 艹 radical                                                                          |
| uni8499.MN3       | 蒙         | Adjusted the design of the top split 艹 radical                                                                          |
| uni8499.inherited | 蒙         | Adjusted the design of the top split 艹 radical                                                                          |
| uni84FC.MN3       | 蓼         | Adjusted the design of the top split 艹 radical                                                                          |
| uni84FC.inherited | 蓼         | Adjusted the design of the top split 艹 radical                                                                          |
| uni8500.inherited | 蔀         | Adjusted the design of the top split 艹 radical                                                                          |
| uni8584.inherited | 薄         | Adjusted the design of the top split 艹 radical                                                                          |
| uni8DEB           | 跫         | Used the TW glyph as the base for the bottom 足 component as it looks closer to the original unreleased uni8DEB-JP glyph |
| uni98E2.MN        | 飢         | Fixed the 乚 bezier stroke quality                                                                                       |
| uni9ACD           | 髍         | Fixed a slightly misaligned shape in the 麻 component                                                                    |
| u23350            | 𣍐        | Adjusted the balance of the left 勿 component in ExtraLight                                                              |
| u249DF            | 𤧟        | Adjusted the balance of the inner 口 component in the 亭 component                                                        |

### Glyphs removed

| Glyph name        | Character | Reason                                                    | New glyph name in Design Fix repository |
| ----------------- | --------- | --------------------------------------------------------- | --------------------------------------- |
| uni35AD.MN        | 㖭         | Moved to Design Fix repository                            | uni35AD                                 |
| uni35CE           | 㗎         | Moved to Design Fix repository                            | uni35CE                                 |
| uni3603           | 㘃         | Moved to Design Fix repository                            | uni3603                                 |
| uni3A52           | 㩒         | Moved to Design Fix repository                            | uni3A52                                 |
| uni3B7B.MN        | 㭻         | Moved to Design Fix repository                            | uni3B7B                                 |
| uni3E74           | 㹴         | Moved to Design Fix repository                            | uni3E74                                 |
| uni4E3D           | 丽         | Moved to Design Fix repository; glyph also modified there | uni4E3D.TW                              |
| uni4E93           | 亓         | Moved to Design Fix repository                            | uni4E93                                 |
| uni4F28.inherited | 伨         | Moved to Design Fix repository                            | uni4F28.HK                              |
| uni4FAF           | 侯         | Moved to Design Fix repository                            | uni4FAF.CN                              |
| uni4FCF.MN        | 俏         | Moved to Design Fix repository                            | uni4FCF.CN                              |
| uni5018.MN        | 倘         | Moved to Design Fix repository                            | uni5018.CN                              |
| uni5019           | 候         | Moved to Design Fix repository                            | uni5019.CN                              |
| uni5029.MN        | 倩         | Moved to Design Fix repository                            | uni5029.CN                              |
| uni503C           | 值         | Moved to Design Fix repository                            | uni503C.HK                              |
| uni507A           | 偺         | Moved to Design Fix repository                            | uni507A.TW                              |
| uni507A.JP        | 偺         | Moved to Design Fix repository                            | uni507A                                 |
| uni50AF.inherited | 傯         | Moved to Design Fix repository                            | uni50AF.TW                              |
| uni516C           | 公         | Moved to Design Fix repository                            | uni516C.E0101                           |
| uni5187           | 冇         | Moved to Design Fix repository                            | uni5187                                 |
| uni51A7           | 冧         | Moved to Design Fix repository                            | uni51A7                                 |
| uni528F           | 劏         | Moved to Design Fix repository                            | uni528F                                 |
| uni5340.inherited | 區         | Moved to Design Fix repository; glyph also modified there | uni5340.TW                              |
| uni53F6           | 叶         | Moved to Design Fix repository                            | uni53F6                                 |
| uni5454           | 呔         | Moved to Design Fix repository                            | uni5454                                 |
| uni546F.MN        | 呯         | Moved to Design Fix repository                            | uni546F                                 |
| uni5478           | 呸         | Moved to Design Fix repository                            | uni5478                                 |
| uni5497           | 咗         | Moved to Design Fix repository                            | uni5497                                 |
| uni549A.MN        | 咚         | Moved to Design Fix repository                            | uni549A                                 |
| uni54D6           | 哖         | Moved to Design Fix repository                            | uni54D6                                 |
| uni54E5.MN        | 哥         | Moved to Design Fix repository                            | uni54E5.CN                              |
| uni54E7           | 哧         | Moved to Design Fix repository                            | uni54E7                                 |
| uni54EA           | 哪         | Moved to Design Fix repository                            | uni54EA                                 |
| uni54EA.MN        | 哪         | Moved to Design Fix repository                            | uni54EA.CN                              |
| uni5511           | 唑         | Moved to Design Fix repository                            | uni5511                                 |
| uni5513           | 唓         | Moved to Design Fix repository                            | uni5513                                 |
| uni551E           | 唞         | Moved to Design Fix repository                            | uni551E                                 |
| uni552D           | 唭         | Moved to Design Fix repository                            | uni552D                                 |
| uni5530           | 唰         | Moved to Design Fix repository                            | uni5530                                 |
| uni5543           | 啃         | Moved to Design Fix repository                            | uni5543                                 |
| uni555D           | 啝         | Moved to Design Fix repository                            | uni555D.CN                              |
| uni5569           | 啩         | Moved to Design Fix repository                            | uni5569                                 |
| uni556A           | 啪         | Moved to Design Fix repository                            | uni556A                                 |
| uni556B.MN        | 啫         | Moved to Design Fix repository                            | uni556B                                 |
| uni5571           | 啱         | Moved to Design Fix repository                            | uni5571                                 |
| uni5572.MN        | 啲         | Moved to Design Fix repository                            | uni5572                                 |
| uni5575           | 啵         | Moved to Design Fix repository                            | uni5575                                 |
| uni559E           | 喞         | Moved to Design Fix repository                            | uni559E.CN                              |
| uni55B1           | 喱         | Moved to Design Fix repository                            | uni55B1                                 |
| uni55B3           | 喳         | Moved to Design Fix repository                            | uni55B3                                 |
| uni55B5           | 喵         | Moved to Design Fix repository                            | uni55B5                                 |
| uni55B5.inherited | 喵         | Moved to Design Fix repository                            | uni55B5.TW                              |
| uni55BC           | 喼         | Moved to Design Fix repository                            | uni55BC.HK                              |
| uni55D4.MN        | 嗔         | Moved to Design Fix repository                            | uni55D4.HK                              |
| uni55F0           | 嗰         | Moved to Design Fix repository                            | uni55F0                                 |
| uni55F2           | 嗲         | Moved to Design Fix repository                            | uni55F2.TW                              |
| uni560C           | 嘌         | Moved to Design Fix repository                            | uni560C                                 |
| uni5613           | 嘓         | Moved to Design Fix repository                            | uni5613                                 |
| uni561E           | 嘞         | Moved to Design Fix repository                            | uni561E                                 |
| uni561F.MN        | 嘟         | Moved to Design Fix repository; glyph also modified there | uni561F                                 |
| uni5622           | 嘢         | Moved to Design Fix repository                            | uni5622                                 |
| uni5625           | 嘥         | Moved to Design Fix repository                            | uni5625                                 |
| uni562E           | 嘮         | Moved to Design Fix repository                            | uni562E                                 |
| uni5665           | 噥         | Moved to Design Fix repository                            | uni5665                                 |
| uni5679           | 噹         | Moved to Design Fix repository                            | uni5679                                 |
| uni56A1           | 嚡         | Moved to Design Fix repository                            | uni56A1                                 |
| uni56BE.inherited | 嚾         | Moved to Design Fix repository                            | uni56BE                                 |
| uni56C6.inherited | 囆         | Moved to Design Fix repository                            | uni56C6                                 |
| uni56DB.MN        | 四         | Moved to Design Fix repository                            | uni56DB.CN                              |
| uni56EA           | 囪         | Moved to Design Fix repository                            | uni56EA                                 |
| uni570A.MN        | 圊         | Moved to Design Fix repository                            | uni570A.CN                              |
| uni574E.MN        | 坎         | Moved to Design Fix repository                            | uni574E.CN                              |
| uni57C2           | 埂         | Moved to Design Fix repository                            | uni57C2                                 |
| uni57F4.MN        | 埴         | Moved to Design Fix repository                            | uni57F4.HK                              |
| uni5807           | 堇         | Moved to Design Fix repository                            | uni5807                                 |
| uni586B           | 填         | Moved to Design Fix repository                            | uni586B.HK                              |
| uni5916.MN        | 外         | Moved to Design Fix repository                            | uni5916.TW                              |
| uni5920           | 夠         | Moved to Design Fix repository                            | uni5920.TW                              |
| uni5929.MN        | 天         | Moved to Design Fix repository                            | uni5929.CN                              |
| uni5950           | 奐         | Moved to Design Fix repository                            | uni5950                                 |
| uni5C64.MN        | 層         | Moved to Design Fix repository                            | uni5C64.CN                              |
| uni5DD4           | 巔         | Moved to Design Fix repository                            | uni5DD4.HK                              |
| uni5E2E.MN        | 帮         | Moved to Design Fix repository                            | uni5E2E.HK                              |
| uni5E3F           | 帿         | Moved to Design Fix repository                            | uni5E3F                                 |
| uni5F12           | 弒         | Moved to Design Fix repository                            | uni5F12                                 |
| uni6050.MN3       | 恐         | Moved to Design Fix repository                            | uni6050.TW                              |
| uni6084.MN        | 悄         | Moved to Design Fix repository                            | uni6084.CN                              |
| uni60A8.MN        | 您         | Moved to Design Fix repository                            | uni60A8.CN                              |
| uni611F.MN3       | 感         | Moved to Design Fix repository                            | uni611F.TW                              |
| uni614E           | 慎         | Moved to Design Fix repository                            | uni614E.HK                              |
| uni61F1.CL1       | 懱         | Moved to Design Fix repository                            | uni61F1                                 |
| uni6225           | 戥         | Moved to Design Fix repository                            | uni6225                                 |
| uni624D.MN        | 才         | Moved to Design Fix repository                            | uni624D.CN                              |
| uni6266           | 扦         | Moved to Design Fix repository                            | uni6266                                 |
| uni62C3           | 拃         | Moved to Design Fix repository                            | uni62C3                                 |
| uni62CB           | 拋         | Moved to Design Fix repository                            | uni62CB                                 |
| uni634E.MN        | 捎         | Moved to Design Fix repository                            | uni634E.CN                              |
| uni6399.MN        | 掙         | Moved to Design Fix repository                            | uni6399.CN                              |
| uni63F8           | 揸         | Moved to Design Fix repository                            | uni63F8.CN                              |
| uni63FC           | 揼         | Moved to Design Fix repository                            | uni63FC                                 |
| uni63FE           | 揾         | Moved to Design Fix repository                            | uni63FE                                 |
| uni6443           | 摃         | Moved to Design Fix repository                            | uni6443                                 |
| uni6482           | 撂         | Moved to Design Fix repository                            | uni6482                                 |
| uni64A2           | 撢         | Moved to Design Fix repository                            | uni64A2                                 |
| uni64CF.inherited | 擏         | Moved to Design Fix repository                            | uni64CF                                 |
| uni6506           | 攆         | Moved to Design Fix repository                            | uni6506                                 |
| uni6530           | 攰         | Moved to Design Fix repository                            | uni6530                                 |
| uni6642.MN3       | 時         | Moved to Design Fix repository                            | uni6642.TW                              |
| uni66DE.inherited | 曞         | Moved to Design Fix repository                            | uni66DE                                 |
| uni67E5           | 查         | Moved to Design Fix repository                            | uni67E5                                 |
| uni690D.MN        | 植         | Moved to Design Fix repository                            | uni690D.HK                              |
| uni696E.MN        | 楮         | Moved to Design Fix repository                            | uni696E.CN                              |
| uni69D9           | 槙         | Moved to Design Fix repository; glyph also modified there | uni69D9.HK                              |
| uni6A57.MN3       | 橗         | Moved to Design Fix repository                            | uni6A57                                 |
| uni6ADD.MN        | 櫝         | Moved to Design Fix repository                            | uni6ADD.CN                              |
| uni6B76.inherited | 歶         | Moved to Design Fix repository                            | uni6B76.HK                              |
| uni6B96.MN        | 殖         | Moved to Design Fix repository                            | uni6B96.HK                              |
| uni6C15           | 氕         | Moved to Design Fix repository                            | uni6C15                                 |
| uni6C18           | 氘         | Moved to Design Fix repository                            | uni6C18                                 |
| uni6C1A           | 氚         | Moved to Design Fix repository                            | uni6C1A                                 |
| uni6C21.MN        | 氡         | Moved to Design Fix repository                            | uni6C21                                 |
| uni6C2A           | 氪         | Moved to Design Fix repository                            | uni6C2A                                 |
| uni6C30.MN        | 氰         | Moved to Design Fix repository                            | uni6C30                                 |
| uni6C39           | 氹         | Moved to Design Fix repository                            | uni6C39.HK                              |
| uni6C46           | 汆         | Moved to Design Fix repository                            | uni6C46.TW                              |
| uni6C69           | 汩         | Moved to Design Fix repository                            | uni6C69                                 |
| uni6C8E.MN        | 沎         | Moved to Design Fix repository                            | uni6C8E.HK                              |
| uni6C9B           | 沛         | Moved to Design Fix repository                            | uni6C9B                                 |
| uni6CB7           | 沷         | Moved to Design Fix repository                            | uni6CB7                                 |
| uni6CF5           | 泵         | Moved to Design Fix repository                            | uni6CF5                                 |
| uni6DE8.MN        | 淨         | Moved to Design Fix repository                            | uni6DE8.CN                              |
| uni6E03.inherited | 渃         | Moved to Design Fix repository                            | uni6E03                                 |
| uni6E2A.inherited | 渪         | Moved to Design Fix repository                            | uni6E2A                                 |
| uni6E61.inherited | 湡         | Moved to Design Fix repository                            | uni6E61                                 |
| uni6EC7.MN        | 滇         | Moved to Design Fix repository                            | uni6EC7.HK                              |
| uni6F11.CL2b      | 漑         | Moved to Design Fix repository                            | uni6F11.E0102                           |
| uni6F72.MN        | 潲         | Moved to Design Fix repository                            | uni6F72                                 |
| uni6FAB.inherited | 澫         | Moved to Design Fix repository                            | uni6FAB                                 |
| uni6FFF.inherited | 濿         | Moved to Design Fix repository                            | uni6FFF                                 |
| uni7006.MN        | 瀆         | Moved to Design Fix repository                            | uni7006.CN                              |
| uni700E.CL1       | 瀎         | Moved to Design Fix repository                            | uni700E                                 |
| uni701E.MN        | 瀞         | Moved to Design Fix repository                            | uni701E.HK                              |
| uni7070.MN        | 灰         | Moved to Design Fix repository                            | uni7070.CN                              |
| uni70EF           | 烯         | Moved to Design Fix repository                            | uni70EF                                 |
| uni710A           | 焊         | Moved to Design Fix repository                            | uni710A                                 |
| uni7117           | 焗         | Moved to Design Fix repository                            | uni7117                                 |
| uni7165           | 煥         | Moved to Design Fix repository                            | uni7165                                 |
| uni722D.MN        | 爭         | Moved to Design Fix repository                            | uni722D.CN                              |
| uni722F.MN        | 爯         | Moved to Design Fix repository                            | uni722F.CN                              |
| uni7258.MN        | 牘         | Moved to Design Fix repository                            | uni7258.CN                              |
| uni72A1.inherited | 犡         | Moved to Design Fix repository                            | uni72A1                                 |
| uni72A2.MN        | 犢         | Moved to Design Fix repository                            | uni72A2.CN                              |
| uni7301           | 猁         | Moved to Design Fix repository                            | uni7301                                 |
| uni7319.MN        | 猙         | Moved to Design Fix repository                            | uni7319.CN                              |
| uni731C.MN        | 猜         | Moved to Design Fix repository                            | uni731C.E0101                           |
| uni740D           | 琍         | Moved to Design Fix repository                            | uni740D                                 |
| uni7471.MN        | 瑱         | Moved to Design Fix repository                            | uni7471.HK                              |
| uni752D           | 甭         | Moved to Design Fix repository                            | uni752D                                 |
| uni7684           | 的         | Moved to Design Fix repository                            | uni7684.E0101                           |
| uni76D4.MN        | 盔         | Moved to Design Fix repository                            | uni76D4.CN                              |
| uni76EF           | 盯         | Moved to Design Fix repository                            | uni76EF                                 |
| uni76F4.MN        | 直         | Moved to Design Fix repository                            | uni76F4.HK                              |
| uni771F           | 真         | Moved to Design Fix repository                            | uni771F.HK                              |
| uni7744.MN        | 睄         | Moved to Design Fix repository                            | uni7744                                 |
| uni775B.MN        | 睛         | Moved to Design Fix repository                            | uni775B.CN                              |
| uni775C.MN        | 睜         | Moved to Design Fix repository                            | uni775C.CN                              |
| uni7779.MN        | 睹         | Moved to Design Fix repository                            | uni7779.CN                              |
| uni777A           | 睺         | Moved to Design Fix repository                            | uni777A                                 |
| uni7785           | 瞅         | Moved to Design Fix repository                            | uni7785                                 |
| uni778B.MN        | 瞋         | Moved to Design Fix repository                            | uni778B.HK                              |
| uni77D7.MN        | 矗         | Moved to Design Fix repository                            | uni77D7.HK                              |
| uni781F           | 砟         | Moved to Design Fix repository                            | uni781F                                 |
| uni7850           | 硐         | Moved to Design Fix repository                            | uni7850                                 |
| uni7889.MN        | 碉         | Moved to Design Fix repository                            | uni7889                                 |
| uni7921           | 礡         | Moved to Design Fix repository                            | uni7921                                 |
| uni7923.CL1       | 礣         | Moved to Design Fix repository                            | uni7923                                 |
| uni7962           | 祢         | Moved to Design Fix repository                            | uni7962.KR                              |
| uni7A0D.MN        | 稍         | Moved to Design Fix repository                            | uni7A0D.CN                              |
| uni7A31.MN        | 稱         | Moved to Design Fix repository                            | uni7A31.CN                              |
| uni7A39.MN        | 稹         | Moved to Design Fix repository                            | uni7A39.HK                              |
| uni7A69.MN        | 穩         | Moved to Design Fix repository                            | uni7A69.TW                              |
| uni7B72.MN        | 筲         | Moved to Design Fix repository                            | uni7B72.CN                              |
| uni7B8F.MN        | 箏         | Moved to Design Fix repository                            | uni7B8F.CN                              |
| uni7B90.MN        | 箐         | Moved to Design Fix repository                            | uni7B90.CN                              |
| uni7C91           | 粑         | Moved to Design Fix repository                            | uni7C91                                 |
| uni7CA9           | 粩         | Moved to Design Fix repository                            | uni7CA9                                 |
| uni7F6E.MN        | 置         | Moved to Design Fix repository                            | uni7F6E.HK                              |
| uni7F7E.MN        | 罾         | Moved to Design Fix repository                            | uni7F7E.CN                              |
| uni7FBF.MN2       | 羿         | Moved to Design Fix repository                            | uni7FBF.TW                              |
| uni7FE5.MN2       | 翥         | Moved to Design Fix repository                            | uni7FE5.TW                              |
| uni7FEC.MN2       | 翬         | Moved to Design Fix repository                            | uni7FEC.TW                              |
| uni7FF1.MN2       | 翱         | Moved to Design Fix repository                            | uni7FF1                                 |
| uni7FF9.MN2       | 翹         | Moved to Design Fix repository                            | uni7FF9.CN                              |
| uni808F           | 肏         | Moved to Design Fix repository                            | uni808F                                 |
| uni80BD           | 肽         | Moved to Design Fix repository                            | uni80BD                                 |
| uni80DC           | 胜         | Moved to Design Fix repository                            | uni80DC                                 |
| uni8137           | 脷         | Moved to Design Fix repository                            | uni8137                                 |
| uni8148.MN        | 腈         | Moved to Design Fix repository                            | uni8148                                 |
| uni81B6           | 膶         | Moved to Design Fix repository                            | uni81B6                                 |
| uni8291.inherited | 芑         | Moved to Design Fix repository                            | uni8291.TW                              |
| uni831C           | 茜         | Moved to Design Fix repository                            | uni831C                                 |
| uni831C.inherited | 茜         | Moved to Design Fix repository                            | uni831C.TW                              |
| uni833F.MN3       | 茿         | Moved to Design Fix repository; glyph also modified there | uni833F                                 |
| uni83C1.MN        | 菁         | Moved to Design Fix repository                            | uni83C1.CN                              |
| uni83C1.MN3       | 菁         | Moved to Design Fix repository; glyph also modified there | uni83C1.HK                              |
| uni8418           | 萘         | Moved to Design Fix repository                            | uni8418                                 |
| uni8418.inherited | 萘         | Moved to Design Fix repository; glyph also modified there | uni8418.HK                              |
| uni84A8.MN        | 蒨         | Moved to Design Fix repository                            | uni84A8.CN                              |
| uni84A8.MN3       | 蒨         | Moved to Design Fix repository                            | uni84A8.HK                              |
| uni8584           | 薄         | Moved to Design Fix repository                            | uni8584.CN                              |
| uni865E           | 虞         | Moved to Design Fix repository                            | uni865E.E0101                           |
| uni86BA.MN        | 蚺         | Moved to Design Fix repository                            | uni86BA                                 |
| uni86D0           | 蛐         | Moved to Design Fix repository                            | uni86D0                                 |
| uni8768           | 蝨         | Moved to Design Fix repository                            | uni8768.CN                              |
| uni8803           | 蠃         | Moved to Design Fix repository                            | uni8803.E0101                           |
| uni897F.MN        | 西         | Moved to Design Fix repository                            | uni897F.CN                              |
| uni898A.inherited | 覊         | Moved to Design Fix repository                            | uni898A.CN                              |
| uni89BF           | 覿         | Moved to Design Fix repository                            | uni89BF                                 |
| uni89BF.MN        | 覿         | Moved to Design Fix repository                            | uni89BF.CN                              |
| uni8B0A           | 謊         | Moved to Design Fix repository                            | uni8B0A                                 |
| uni8C6C.MN        | 豬         | Moved to Design Fix repository                            | uni8C6C.CN                              |
| uni8D16.MN        | 贖         | Moved to Design Fix repository                            | uni8D16.CN                              |
| uni8D6D.MN        | 赭         | Moved to Design Fix repository                            | uni8D6D.CN                              |
| uni8D96           | 趖         | Moved to Design Fix repository                            | uni8D96                                 |
| uni8D9F.MN        | 趟         | Moved to Design Fix repository                            | uni8D9F.CN                              |
| uni8DB4           | 趴         | Moved to Design Fix repository                            | uni8DB4.TW                              |
| uni8DD8.MN        | 跘         | Moved to Design Fix repository                            | uni8DD8                                 |
| uni8DE6           | 跦         | Moved to Design Fix repository                            | uni8DE6                                 |
| uni8DE9           | 跩         | Moved to Design Fix repository                            | uni8DE9                                 |
| uni8DEB.MN3       | 跫         | Moved to Design Fix repository; glyph also modified there | uni8DEB.TW                              |
| uni8E0E           | 踎         | Moved to Design Fix repository                            | uni8E0E                                 |
| uni8E29.MN        | 踩         | Moved to Design Fix repository                            | uni8E29                                 |
| uni8E2D.MN        | 踭         | Moved to Design Fix repository                            | uni8E2D.HK                              |
| uni8E5A           | 蹚         | Moved to Design Fix repository                            | uni8E5A                                 |
| uni8E66.MN        | 蹦         | Moved to Design Fix repository                            | uni8E66                                 |
| uni8E67           | 蹧         | Moved to Design Fix repository                            | uni8E67                                 |
| uni8E87.MN        | 躇         | Moved to Design Fix repository                            | uni8E87.CN                              |
| uni8E87.MN3       | 躇         | Moved to Design Fix repository                            | uni8E87.TW                              |
| uni8E91           | 躑         | Moved to Design Fix repository                            | uni8E91                                 |
| uni8EDA           | 軚         | Moved to Design Fix repository                            | uni8EDA                                 |
| uni8F0B           | 輋         | Moved to Design Fix repository                            | uni8F0B                                 |
| uni911F           | 鄟         | Moved to Design Fix repository                            | uni911F                                 |
| uni9150           | 酐         | Moved to Design Fix repository                            | uni9150                                 |
| uni915E           | 酞         | Moved to Design Fix repository                            | uni915E                                 |
| uni916E           | 酮         | Moved to Design Fix repository                            | uni916E                                 |
| uni916F           | 酯         | Moved to Design Fix repository                            | uni916F                                 |
| uni95AA           | 閪         | Moved to Design Fix repository                            | uni95AA                                 |
| uni95D0.MN        | 闐         | Moved to Design Fix repository                            | uni95D0.HK                              |
| uni96B1.MN        | 隱         | Moved to Design Fix repository                            | uni96B1.TW                              |
| uni9704.MN        | 霄         | Moved to Design Fix repository                            | uni9704.CN                              |
| uni975A.MN        | 靚         | Moved to Design Fix repository                            | uni975A.CN                              |
| uni985B           | 顛         | Moved to Design Fix repository                            | uni985B.HK                              |
| uni9A5F.MN        | 驟         | Moved to Design Fix repository                            | uni9A5F.TW                              |
| uni9AAB.inherited | 骫         | Moved to Design Fix repository                            | uni9AAB.HK                              |
| uni9AB3           | 骳         | Moved to Design Fix repository                            | uni9AB3.HK                              |
| uni9B5F           | 魟         | Moved to Design Fix repository                            | uni9B5F                                 |
| uni9B60           | 魠         | Moved to Design Fix repository                            | uni9B60                                 |
| uni9B69           | 魩         | Moved to Design Fix repository                            | uni9B69                                 |
| uni9B7D           | 魽         | Moved to Design Fix repository                            | uni9B7D                                 |
| uni9B95           | 鮕         | Moved to Design Fix repository                            | uni9B95                                 |
| uni9B98           | 鮘         | Moved to Design Fix repository                            | uni9B98                                 |
| uni9BD3           | 鯓         | Moved to Design Fix repository                            | uni9BD3.TW                              |
| uni9D4B           | 鵋         | Moved to Design Fix repository                            | uni9D4B                                 |
| uni9DD2           | 鷒         | Moved to Design Fix repository                            | uni9DD2                                 |
| uni9EF7.MN        | 黷         | Moved to Design Fix repository                            | uni9EF7.CN                              |
| u20779            | 𠝹        | Moved to Design Fix repository                            | u20779                                  |
| u20EAC            | 𠺬        | Moved to Design Fix repository                            | u20EAC                                  |
| u2107B.MN         | 𡁻        | Moved to Design Fix repository                            | u2107B                                  |
| u210C1.MN         | 𡃁        | Moved to Design Fix repository                            | u210C1                                  |
| u23CB7.inherited2 | 𣲷        | Moved to Design Fix repository                            | u23CB7                                  |
| u25562            | 𥕢        | Moved to Design Fix repository                            | u25562                                  |
| u26C21.MN1        | 𦰡        | Moved to Design Fix repository                            | u26C21                                  |
| u26C21.MN3        | 𦰡        | Moved to Design Fix repository                            | u26C21.HK                               |
| u2F8B2            | 成        | Moved to Design Fix repository                            | u2F8B2                                  |

## 2026-09-27 *(v0.009)*

*This minor update has glyph adjustments for some existing characters, a few miscellaneous additions, and also includes complete support for Big5 and HKSCS for characters with the 骨 radical, some of them redesigned to JP aesthetics, for no reason at all.*

*In addition, the OTF and TTF font filenames would now not have dashes on the family name, because dashes are reserved for separating the weight name from the family name, so it is* WIPSHDCAllTraditionalSans-ExtraLight.otf *instead of* WIPSHDC-All-Traditional-Sans-ExtraLight.otf, *for example. This is to comply with modern OpenType and PostScript specifications.*

*A refactoring of this repository along with the updated glyph list tables is still in progress. The total glyphs is now 1353.*

### Glyphs added

| Glyph name        | Character | Notes                                                                                                                                                                                      |
| ----------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| uni526A.MN        | 剪         | This glyph will be moved to Design Fix in the next update                                                                                                                                  |
| uni5E2E           | 帮         | Simplified character, part of HKSCS                                                                                                                                                        |
| uni5E2E.CL1       | 帮         | Simplified character, part of HKSCS, variant where the third stroke of the left 丰 component in 邦 is an angled stroke, and the first stroke is a 丿 stroke.                                  |
| uni5E2E.MN        | 帮         | Simplified character, part of HKSCS, variant where the first stroke of the left 丰 component in 邦 is a 丿 stroke. Redesigned HK glyph, so it will be moved to Design fix in the next update. |
| uni6B0A.inherited | 權         | Modified from Chiukong Gothic, redone with v2.005 outlines                                                                                                                                 |
| uni8319           | 茙         | Uncommon Big5 L2 character, bottom 戎 component follows the look of the uni620E-JP glyph |
| uni8319.inherited | 茙         | Uncommon Big5 L2 character, variant with the split 艹 stroke and the bottom 戎 component following the look of the uni620E-JP glyph |
| uni833F           | 茿         | Uncommon Big5 L2 character, variant where the 巩 component is ⿰工卂 (and therefore the current glyph has been renamed to uni833F.alt1)                                                        |
| uni833F.CL1       | 茿         | Uncommon Big5 L2 character, variant where the 巩 component is ⿰工卂 with the split 艹 stroke                                                                                                   |
| uni9AAB           | 骫         | Uncommon Big5 L2 character                                                                                                                                                                 |
| uni9AAB.inherited | 骫         | Uncommon Big5 L2 character, glyph follows v1 JP glyph in Serif                                                                                                                             |
| uni9AB1           | 骱         | Part of the GB12345, jf7000 Taiwan and Big5 L2 character sets                                                                                                                              |
| uni9AB3           | 骳         | Uncommon Big5 L2 character. This glyph will be moved to Design Fix in the next update as this is a redesigned HK glyph.                                                                    |
| uni9ABA           | 骺         | Part of the GB12345 and HKSCS character sets                                                                                                                                               |
| uni9ABD.MN        | 骽         | Uncommon HKSCS character, modern variant |
| uni9ABF           | 骿         | Uncommon Big5 L2 and jf7000 Taiwan character, making the Kyujitai-style 幷 component consistent across similar characters                                                                   |
| uni9ABF.MN        | 骿         | Uncommon Big5 L2 and jf7000 Taiwan character, modern variant. This glyph might be moved to Design Fix in the next update as this is a redesigned HK glyph.                                 |
| uni9AC7           | 髇         | Uncommon Big5 L2 character                                                                                                                                                                 |
| uni9ACA           | 髊         | Uncommon Big5 L2 character. This glyph might be moved to Design Fix in the next update as this is a redesigned HK glyph.                                                                   |
| uni9ACD           | 髍         | Uncommon Big5 L2 character                                                                                                                                                                 |

### Glyphs modified

| Glyph name  | Character | Notes                                                                                                                           |
| ----------- | --------- | ------------------------------------------------------------------------------------------------------------------------------- |
| uni41F6     | 䇶         | Adjusted the top 𥫗 radical in Heavy                                                                                            |
| uni61F1.CL1 | 懱         | Adjusted glyph to make it more visually consistent with the corresponding glyph that is redesigned in the [V1 Revival](/../../tree/main/Sources/V1-Revival) repository |
| uni62CB     | 拋         | Adjusted glyph shapes to make it more visually consistent with U+62CB 拋 uploaded to the [Missing JP](/../../tree/main/Sources/Missing-JP-Glyphs) repository |
| uni63DE.CL1 | 揞         | Adjusted proportion of horizontal stroke 音 component |
| uni9AC2     | 髂         | Adjusted proportion of 骨 radical as there is a bit too much space between components in ExtraLight |

### Glyphs renamed

| Glyph name              | Character | Notes                                                                                                                                                     |
| ----------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni833F -> uni833F.alt1 | 茿         | The TW-style 巩 component is incompatible with the CL rules in the [glyph policy](glyph-policy.md), so it is renamed to alt1 due to the unsplit 艹 radical. |

## 2026-08-23 *(v0.008)*

*This update includes modern forms of the 肖, 青, 龹, 鬲, and 賣 components, covering GB12345 and jf7000 Base. A few glyphs with the MN2 羽 component and 尚 component are also included, which means they're not fully covered in this update. In addition, a few MN3 glyphs are included which are JP-style redesigns of TW glyphs, like 改 and 寺 component (experimental). And finally some miscellaneous fixes and additions.*

*This update will be the final time I will include minor design fixes for existing JP/KR glyphs, as the Feet Fix repository will be renamed to "Design Fix" (which also means any future minor fixes for Serif glyphs which can still potentially fit within the official SHSerif regional glyph policy will also be included). Expect some glyphs to be removed from this subfolder and migrated there in the next ~~0.009~~ 0.010 update.*

*The glyph list still isn't updated again due to lack of time. There are 1333 glyphs in this repository.*

### Glyphs added

| Glyph name         | Character | Notes                                                                                                                                                                                             |
| ------------------ | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni3603            | 㘃         | Out of scope character, but can appear when advertising rojak (啰㘃/囉㘃) dish in Singapore. Redesigned to JP-style. No variants planned due to it being off-scope.                                   |
| uni4FAF            | 侯         | Changed top right folding stroke to an angled stroke to make the top-right ユ component consistent with other similar characters and to fix Adobe-Japan1 component inconsistency.                  |
| uni4FCF.MN         | 俏         |                                                                                                                                                                                                   |
| uni5018.MN         | 倘         |                                                                                                                                                                                                   |
| uni5019            | 候         | Changed top right folding stroke to an angled stroke to make the top-right ユ component consistent with other similar characters and to fix Adobe-Japan1 component inconsistency.                  |
| uni5026.MN         | 倦         |                                                                                                                                                                                                   |
| uni5029.MN         | 倩         |                                                                                                                                                                                                   |
| uni5224.MN         | 判         | Improved design of Chiukong Gothic glyph                                                                                                                                                          |
| uni5377.MN         | 卷         |                                                                                                                                                                                                   |
| uni54EA            | 哪         | Adjusted the left 口 proportion to match CN glyph which looks better                                                                                                                               |
| uni54EA.MN         | 哪         | Adjusted proportions of the CN glyph to match the JP glyph                                                                                                                                        |
| uni5513            | 唓         | Raised the height of the 口 radical on the Iwata-designed JP glyph to make it look more consistent with other Adobe-designed JP glyphs                                                             |
| uni5546.MN         | 商         | Modern variant where the inner 儿 does not have a hook on the right, similar to IBM Plex Sans TC and other commercial fonts                                                                        |
| uni5577.CL1        | 啷         | Horizontal stroke variant of 郞                                                                                                                                                                    |
| uni5577.inherited  | 啷         | Horizontal stroke variant of 郎                                                                                                                                                                    |
| uni559E            | 喞         | Redesigned the CN glyph to JP-style                                                                                                                                                               |
| uni55CC.MN         | 嗌         | Modified from Chiukong Gothic                                                                                                                                                                     |
| uni55DD.MN2        | 嗝         |                                                                                                                                                                                                   |
| uni564F.MN2        | 噏         | Part of jf7000 Cantonese; MN2 variant with the modern 羽 component                                                                                                                                 |
| uni56DB.MN         | 四         | Modern variant where the inner 儿 does not have a hook on the right, similar to IBM Plex Sans TC and other commercial fonts                                                                        |
| uni56E7.MN         | 囧         | Modern variant where the inner 儿 does not have a hook on the right, similar to IBM Plex Sans TC and other commercial fonts                                                                        |
| uni5708.MN         | 圈         |                                                                                                                                                                                                   |
| uni570A.MN         | 圊         | Part of GB12345 and Big5 L2                                                                                                                                                                       |
| uni5865            | 塥         | Part of GB12345 and Big5 L2                                                                                                                                                                       |
| uni5865.MN2        | 塥         | Part of GB12345 and Big5 L2                                                                                                                                                                       |
| uni5871.CL1        | 塱         | Horizontal stroke variant of 朗                                                                                                                                                                    |
| uni5871.inherited  | 塱         | Horizontal stroke variant of 朗, alongside 月 having unconnected horizontal strokes                                                                                                                 |
| uni5871.inherited2 | 塱         | Horizontal stroke variant of 朗, alongside 月 having unconnected horizontal strokes                                                                                                                 |
| uni5892            | 墒         | Part of GB12345 and HKSCS                                                                                                                                                                         |
| uni5892.CL1        | 墒         | Part of GB12345 and HKSCS; horizontal stroke variant of 商                                                                                                                                         |
| uni5A67.MN         | 婧         | Part of GB12345, Big5 L2 and jf7000 Naming                                                                                                                                                        |
| uni5AAF            | 媯         | Part of Big5 L2; Source Separation Rule character (CL form points to U+5B00 嬀); redesigned to JP-style                                                                                            |
| uni5B75.MN         | 孵         |                                                                                                                                                                                                   |
| uni5CED.MN         | 峭         |                                                                                                                                                                                                   |
| uni5E3F            | 帿         | KSX 1001 character. Removed the nubbing in the top-right ユ component to make it consistent with other similar characters and to fix Adobe-Japan1/Iwata-designed JP glyph component inconsistency. |
| uni5F65.MN         | 彥         | Modern variant where the horizontal stroke in the middle 厂 component does not cross                                                                                                               |
| uni6084.MN         | 悄         |                                                                                                                                                                                                   |
| uni634E.MN         | 捎         |                                                                                                                                                                                                   |
| uni6372.MN         | 捲         |                                                                                                                                                                                                   |
| uni63F8            | 揸         | Redesigned the CN glyph to JP-style                                                                                                                                                               |
| uni64F2.MN         | 擲         |                                                                                                                                                                                                   |
| uni6539.MN3        | 改         | Variant where the left 己 component has the ending 𠄌 split stroke instead of 乚. Some commercial fonts which retain some old-style printing forms have this characteristic.                        |
| uni6642.MN3        | 時         | Redesigned the TW glyph to JP-style                                                                                                                                                               |
| uni684A.MN         | 桊         | Part of GB12345, HKSCS and jf7000 Taiwan                                                                                                                                                          |
| uni6ADD.MN         | 櫝         | Redesigned the CN glyph to JP-style (possibly close to the unreleased KR glyph)                                                                                                                   |
| uni6B4C.alt1       | 歌         | Stylistic variant where the left 哥 component retains JP form while the right 欠 component is split (follows modern forms)                                                                          |
| uni7006.MN         | 瀆         | Redesigned the CN glyph to JP-style (possibly close to the unreleased KR glyph)                                                                                                                   |
| uni701E.MN         | 瀞         | Redesigned the TW glyph to JP-style                                                                                                                                                               |
| uni70AC            | 炬         | Improved design of Chiukong Gothic glyph                                                                                                                                                          |
| uni71A0            | 熠         | Removed the hook in the classic 羽 component, to fix Adobe-Japan1 component inconsistency                                                                                                          |
| uni71A0.MN2        | 熠         |                                                                                                                                                                                                   |
| uni7258.MN         | 牘         | Redesigned the CN glyph to JP-style (possibly close to the unreleased KR glyph)                                                                                                                   |
| uni72A2.MN         | 犢         | Redesigned the CN glyph to JP-style (possibly close to the unreleased KR glyph)                                                                                                                   |
| uni737B.MN2        | 獻         |                                                                                                                                                                                                   |
| uni7583            | 疃         | Part of GB12345 and HKSCS; Serif had a v1 JP glyph                                                                                                                                                |
| uni7654            | 癔         | Part of GB12345 and HKSCS; Serif had a v1 JP glyph                                                                                                                                                |
| uni775B.MN         | 睛         | Redesigned the CN glyph to JP-style                                                                                                                                                               |
| uni777A            | 睺         | Removed the nubbing in the top-right ユ component to make it consistent with other similar characters and to fix Adobe-Japan1 component inconsistency.                                             |
| uni7A0D.MN         | 稍         |                                                                                                                                                                                                   |
| uni7A4F            | 穏         | Japanese Shinjitai character, however, for consistency sake, classic forms will apply here                                                                                                        |
| uni7A4F.MN         | 穏         | Japanese Shinjitai character, however, for consistency sake, modern TC forms will apply here                                                                                                      |
| uni7B49.MN3        | 等         | Redesigned the TW glyph to JP-style (although the 𥫗 component remains JP-style). Inherited Glyphs acceptable variant                                                                             |
| uni7B72.MN         | 筲         | Part of GB12345, Big5 L2 and jf7000 Cantonese                                                                                                                                                     |
| uni7B90.MN         | 箐         | Part of GB12345, Big5 L2 and jf7000 Naming                                                                                                                                                        |
| uni7D83.MN         | 綃         | Part of GB12345 and Big5 L2                                                                                                                                                                       |
| uni7DA3.MN         | 綣         | Part of GB12345 and Big5 L2 and jf7000 Base                                                                                                                                                       |
| uni7DAA.MN         | 綪         | Part of Big5 L2 and jf7000 Naming                                                                                                                                                                 |
| uni7FBC.inherited  | 羼         | Redesigned the CN glyph to JP-style                                                                                                                                                               |
| uni7FBF.MN2        | 羿         |                                                                                                                                                                                                   |
| uni7FE5.MN1        | 翥         | Variant where the top 者 component does not have the 丶 stroke, but the bottom 羽 component remains in the classic form                                                                              |
| uni7FE5.MN2        | 翥         | Variant where the top 者 component does not have the 丶 stroke and the bottom 羽 component is the modern form                                                                                        |
| uni7FE6.MN2        | 翦         |                                                                                                                                                                                                   |
| uni7FEC.MN2        | 翬         |                                                                                                                                                                                                   |
| uni7FEE.MN2        | 翮         |                                                                                                                                                                                                   |
| uni7FF3.CL1        | 翳         | Variant where the top-left 医 component follows TW/HK forms but everything else is classic form                                                                                                    |
| uni7FF3.MN2        | 翳         | Variant where the bottom 羽 component is the modern form                                                                                                                                           |
| uni7FF3.MN3        | 翳         | Variant where the top-left 医 component follows TW/HK forms and the bottom 羽 component is the modern form                                                                                          |
| uni7FF9.MN2        | 翹         |                                                                                                                                                                                                   |
| uni8188.MN2        | 膈         |                                                                                                                                                                                                   |
| uni8244.MN         | 艄         | Part of GB12345 and Big5 L2                                                                                                                                                                       |
| uni831C            | 茜         | Modern variant where the inner 儿 does not have a hook on the right, similar to IBM Plex Sans TC and other commercial fonts                                                                        |
| uni831C.inherited  | 茜         | Modern variant where the inner 儿 does not have a hook on the right, similar to IBM Plex Sans TC and other commercial fonts; variant has a split 艹 stroke                                          |
| uni83C1.MN         | 菁         | Redesigned the CN glyph to JP-style                                                                                                                                                               |
| uni83C1.MN3        | 菁         | Redesigned the HK glyph to JP-style                                                                                                                                                               |
| uni83C1.inherited  | 菁         | Variant has a split 艹 stroke but 靑 is classic form                                                                                                                                                |
| uni84A8.MN         | 蒨         | Redesigned the CN glyph to JP-style                                                                                                                                                               |
| uni84A8.MN3        | 蒨         | Redesigned the HK glyph to JP-style                                                                                                                                                               |
| uni84A8.inherited  | 蒨         | Variant has a split 艹 stroke but 靑 is classic form                                                                                                                                                |
| uni8534.inherited  | 蔴         | Part of HKSCS and jf7000 Cantonese; variant has a split 艹 stroke                                                                                                                                  |
| uni8737.MN         | 蜷         |                                                                                                                                                                                                   |
| uni878D.MN2        | 融         |                                                                                                                                                                                                   |
| uni897F.MN         | 西         | Modern variant where the inner 儿 does not have a hook on the right, similar to IBM Plex Sans TC and other commercial fonts                                                                        |
| uni89BF            | 覿         | Design fix for the left 𧶠 component in classic form                                                                                                                                              |
| uni89BF.MN         | 覿         | Redesigned the CN glyph to JP-style (possibly close to the unreleased KR glyph)                                                                                                                   |
| uni8B4C.MN         | 譌         | Part of jf7000 Cantonese; right side is 為, redesigned to JP-style                                                                                                                                 |
| uni8B9E.MN2        | 讞         | Part of GB12345 and Big5 L2 and jf7000 Base                                                                                                                                                       |
| uni8B9F.MN         | 讟         | Less common Big5 L2 character                                                                                                                                                                     |
| uni8CFA.MN         | 賺         | Slightly improved design of Chiukong Gothic glyph                                                                                                                                                 |
| uni8D16.MN         | 贖         | Redesigned the CN glyph to JP-style (possibly close to the unreleased KR glyph)                                                                                                                   |
| uni8D9F.MN         | 趟         | Slight adjustment to the CN glyph                                                                                                                                                                 |
| uni8DA3.MN         | 趣         | Redesigned the top-right 取 component to modern style                                                                                                                                              |
| uni8E21.MN         | 踡         | Part of Big5 L1 (although uncommon)                                                                                                                                                               |
| uni8E91            | 躑         | Design fix for the middle 奠 component in classic form                                                                                                                                             |
| uni8E91.MN         | 躑         |                                                                                                                                                                                                   |
| uni8FDC            | 远         | Simplified character with two-dot 辶 component                                                                                                                                                     |
| uni92B7.MN         | 銷         |                                                                                                                                                                                                   |
| uni9308.MN         | 錈         | Part of GB12345 and Big5 L2                                                                                                                                                                       |
| uni9398.MN2        | 鎘         |                                                                                                                                                                                                   |
| uni9454            | 鑔         | Part of GB12345 and HKSCS                                                                                                                                                                         |
| uni9694.MN2        | 隔         |                                                                                                                                                                                                   |
| uni96A0            | 隠         | Japanese Shinjitai character, however, for consistency sake, classic forms will apply here                                                                                                        |
| uni96A0.MN         | 隠         | Japanese Shinjitai character, however, for consistency sake, modern TC forms will apply here                                                                                                      |
| uni9704.MN         | 霄         |                                                                                                                                                                                                   |
| uni994A            | 饊         | Replaced the right 散 component with shapes from a JP glyph with similar component                                                                                                                 |
| uni9962            | 饢         | Chiukong Gothic glyph                                                                                                                                                                             |
| uni9B08.MN         | 鬈         | Part of GB12345 and Big5 L2                                                                                                                                                                       |
| uni9B32.MN2        | 鬲         |                                                                                                                                                                                                   |
| uni9B3B.MN2        | 鬻         | Part of GB12345 and Big5 L2 and jf7000 Base                                                                                                                                                       |
| uni9B48.MN         | 魈         | Part of GB12345 and Big5 L2                                                                                                                                                                       |
| uni9C30.MN2        | 鰰         | Part of jf7000 Japan and JIS L2; extended Shinjitai character due to the middle 礻 component in modern form                                                                                        |
| uni9DCA            | 鷊         | Less common Big5 L2 character                                                                                                                                                                     |
| uni9DCA.MN2        | 鷊         | Less common Big5 L2 character                                                                                                                                                                     |
| uni9EF7.MN         | 黷         | Redesigned the CN glyph to JP-style (possibly close to the unreleased KR glyph)                                                                                                                   |
| uni9F08.MN         | 鼈         | Part of HKSCS and jf7000 Cantonese                                                                                                                                                                |
| uni9F37.MN         | 鼷         | Part of GB12345 and Big5 L2                                                                                                                                                                       |
| uni9F7E            | 齾         | Less common Big5 L2 character                                                                                                                                                                     |
| uni9F7E.MN2        | 齾         | Less common Big5 L2 character                                                                                                                                                                     |
| u30EDE.inherited   | 𰻞        | Inherited variant where the 月 component has unconnected horizontal strokes, since the Simplified Inherited variant already exists                                                                 |

### Glyphs modified

| Glyph name        | Character | Notes                                                                                                                      |
| ----------------- | --------- | -------------------------------------------------------------------------------------------------------------------------- |
| uni5577           | 啷         | Slightly improved the 𠄌 stroke in the middle 良 component                                                                  |
| uni5871           | 塱         | Slightly improved the 𠄌 stroke in the top-left 良 component                                                                |
| uni5871.MN        | 塱         | Slightly improved the 𠄌 stroke in the top-left 良 component                                                                |
| uni5ECA.CL1       | 廊         | Adjusted the thickness of the first horizontal stroke in the 郞 component and its proportions for optical tweaking in Heavy |
| uni5ECA.inherited | 廊         | Adjusted the thickness of the first horizontal stroke in the 郎 component and its proportions for optical tweaking in Heavy |
| uni76D4.MN        | 盔         | Adjusted the 丿 stroke in the top 𠂇 component for better proportions                                                       |
| uni8148.MN        | 腈         | Slightly adjusted the proportions of the bottom-right 月 component                                                          |
| uni975A.MN        | 靚         | Optically adjusted the stems in the bottom-left 月 component in Heavy                                                       |
| uni975B.MN        | 靛         | Optically adjusted the stems in the bottom-left 月 component in Heavy                                                       |
| uni994A.MN        | 饊         | Replaced the right 散 component with shapes from a JP glyph with similar component                                          |
| u210C1.MN         | 𡃁        | Optically adjusted the stems in the bottom-middle 月 component in Heavy                                                     |

### Glyphs renamed

| Glyph name                | Character | Notes                                                                                           |
| ------------------------- | --------- | ----------------------------------------------------------------------------------------------- |
| uni7FE9.MN -> uni7FE9.MN2 | 翩         | The variant with the modern 羽 component is now named MN2 as per [glyph policy](glyph-policy.md) |
| uni7FF1.MN -> uni7FF1.MN2 | 翱         | The variant with the modern 羽 component is now named MN2 as per [glyph policy](glyph-policy.md) |

## 2026-05-16 *(v0.007)*

*This update finally covers all the jf7000 Cantonese characters that do not have a JP glyph, both CL and MN forms are included.*

*In addition, the characters with some components like 齊, ⿵𣎆？ (e.g. 羸, 贏, etc.) and 才 have been optimised for Traditional Chinese, even including less common characters (with the exception of 齊). For 齊, due to the custom design of 丫 that is better optimised for Chinese, the characters containing this component have been modified from the JP design for consistency, and will apply to both CL and MN forms.*

*And finally Extension B (and higher) characters for jf7000 Naming are also included, and some miscellaneous fixes and additions.*

*Also of note, uni5C58 (屘) is checked to be an visually unmodified glyph from Chiukong Gothic, so it will now be marked with 🟣, even if there are manual node fixes (due to minor technical issues when importing Chiukong Gothic's sources into Glyphs).*

*The glyph list still isn't updated for the time being as I do not have much time for my project nowadays, however, it will be done by June, maybe separate from any repository update. There are 1205 glyphs in this repository.*

### Glyphs added

| Glyph name        | Character | Notes                                                                                                                                                                                                               |
| ----------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni35AD           | 㖭         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni35AD.MN        | 㖭         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni35CE           | 㗎         | Part of jf7000 Cantonese. Very minor adjustments being made.                                                                                                                                                        |
| uni362D           | 㘭         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni39EC           | 㧬         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni39EC.MN3       | 㧬         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni3A52           | 㩒         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni3B7B.MN        | 㭻         | Less common HKSCS character. Modified from glyph in [V1 Revival](/../../tree/main/Sources/V1-Revival) repository                                                                                                    |
| uni3DEB           | 㷫         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni4E78           | 乸         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni5115           | 儕         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni5187           | 冇         | Very slight adjustments to 冂 to match Adobe-designed JP glyphs                                                                                                                                                      |
| uni51A7           | 冧         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni528F           | 劏         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni5497           | 咗         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni54E3           | 哣         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni5502           | 唂         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni5569           | 啩         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni556B           | 啫         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni556B.MN        | 啫         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni5571           | 啱         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni55B1           | 喱         | Slight adjustments being made.                                                                                                                                                                                      |
| uni55BC           | 喼         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni55F0           | 嗰         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni5622           | 嘢         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni5625           | 嘥         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni568C           | 嚌         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni56A1           | 嚡         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni56BE.inherited | 嚾         | Raised the height of the 口 radical to make it look more consistent with other Adobe-designed JP glyphs, and this is ironically based on an Adobe-designed JP glyph                                                  |
| uni56BF           | 嚿         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni56BF.JP        | 嚿         | Part of jf7000 Cantonese. Follows the Moji-Joho-Kiban character set.                                                                                                                                                |
| uni56BF.inherited | 嚿         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni56CE.MN        | 囎         | JIS L2 character, however, they do have an Extended Shinjitai variant, uni56CEuE0101-JP, which this glyph is based on                                                                                               |
| uni5AF2           | 嫲         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni5B34.CL1       | 嬴         | Variant where the bottom right component is 凡 while the top 亡 is JP Kyujitai form.                                                                                                                                  |
| uni5B34.MN3       | 嬴         | Variant where the bottom right is ⿹㇈乂 while the top 亡 is KR form.                                                                                                                                                   |
| uni6165.MN        | 慥         | Less common Big5 L2 character.                                                                                                                                                                                      |
| uni6225           | 戥         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni624D.MN        | 才         | Redesigned CN glyph to make it more JP-like                                                                                                                                                                         |
| uni62C3           | 拃         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni63B9           | 掹         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni63FC           | 揼         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni63FE           | 揾         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni64E0           | 擠         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni6C28           | 氨         | Adjusted the proportion of 安 as per [this issue in Shanggu Sans](https://github.com/GuiWonder/Shanggu/issues/171), but keeping JP glyph as the base, unlike Shanggu Sans which uses CN as the base.                 |
| uni6C39           | 氹         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni6ED5.MN        | 滕         | Chiukong Gothic glyph                                                                                                                                                                                               |
| uni6ED8           | 滘         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni6FDF           | 濟         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni71F6           | 燶         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni76EF           | 盯         | Slight adjustments being made.                                                                                                                                                                                      |
| uni7744           | 睄         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni7744.MN        | 睄         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni7793           | 瞓         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni798A.MN2       | 禊         | Part of GB12345                                                                                                                                                                                                     |
| uni7B1D           | 笝         | Less common Big5 L2 character. Modified from glyph in [V1 Revival](/../../tree/main/Sources/V1-Revival) repository, because 又 can have a throw stroke inside 囗. The v1 JP glyph didn't originally have such a form. |
| uni7C0C.MN        | 簌         | Part of GB12345. Separated the 欠 component.                                                                                                                                                                         |
| uni7CED           | 糭         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni7FB8.CL1       | 羸         | Variant where the bottom right component is 凡 while the top 亡 is JP Kyujitai form.                                                                                                                                  |
| uni7FB8.MN3       | 羸         | Variant where the bottom right is ⿹㇈乂 while the top 亡 is KR form.                                                                                                                                                   |
| uni8061           | 聡         | Japanese Shinjitai character based on uni8061uE0101-JP, but for some reason the 耳 radical follows CN form and there is no JP form of the radical in Adobe-Japan1 at all.                                            |
| uni8137           | 脷         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni81B6           | 膶         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni81CD           | 臍         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni81DD.CL1       | 臝         | Less common Big5 L2 character. Variant where the bottom right component is 凡 while the top 亡 is JP Kyujitai form.                                                                                                   |
| uni81DD.MN3       | 臝         | Less common Big5 L2 character. Variant where the bottom right is ⿹㇈乂 while the top 亡 is KR form.                                                                                                                    |
| uni85BA           | 薺         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni85BA.inherited | 薺         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫. Split 艹 radical variant.                                                                                                       |
| uni8803           | 蠃         | Less common Big5 L2 character. Default variant where the bottom right component 卂 is 乚, not ㇂, due to Adobe-Japan1 component inconsistency.                                                                         |
| uni8803.CL1       | 蠃         | Less common Big5 L2 character. Variant where the bottom right is 凡 while the top 亡 is KR form.                                                                                                                      |
| uni8803.MN1       | 蠃         | Less common Big5 L2 character. Variant where the bottom right component is 凡 while the top 亡 is KR form.                                                                                                            |
| uni8803.MN3       | 蠃         | Less common Big5 L2 character. Variant where the bottom right is ⿹㇈乂 while the top 亡 is KR form.                                                                                                                    |
| uni8803.inherited | 蠃         | Less common Big5 L2 character. Because of this ㇂ stroke in 卂, I might as well make an Inherited Glyphs variant, basically changing 一 to 丶 in 卂.                                                                     |
| uni88C7           | 裇         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni8A9A.MN        | 誚         | Part of jf7000 base, modern variant                                                                                                                                                                                 |
| uni8AFC.MN        | 諼         | Part of jf7000 base, modern variant                                                                                                                                                                                 |
| uni8D0F           | 贏         | Variant where the bottom right component is 凡 while the top 亡 is JP Kyujitai form.                                                                                                                                  |
| uni8D0F.MN3       | 贏         | Variant where the bottom right is ⿹㇈乂 while the top 亡 is KR form.                                                                                                                                                   |
| uni8E0E           | 踎         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni8E8B           | 躋         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni8EDA           | 軚         | Part of jf7000 Cantonese. Very minor adjustments being made.                                                                                                                                                        |
| uni8F0B           | 輋         | Part of jf7000 Cantonese                                                                                                                                                                                            |
| uni91EE           | 釮         | Less common Big5 L2 character.                                                                                                                                                                                      |
| uni93D3           | 鏓         | Less common HKSCS character.                                                                                                                                                                                        |
| uni973D           | 霽         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni975A.MN        | 靚         | Used JP glyph as the base instead of CN glyph                                                                                                                                                                       |
| uni9A58.CL1       | 驘         | Less common HKSCS character. Variant where the bottom right component is 凡 while the top 亡 is JP Kyujitai form.                                                                                                     |
| uni9A58.MN3       | 驘         | Less common HKSCS character. Variant where the bottom right is ⿹㇈乂 while the top 亡 is KR form.                                                                                                                      |
| uni9E88           | 麈         | Part of GB12345                                                                                                                                                                                                     |
| uni9F12.MN        | 鼒         | Less common Big5 L2 character.                                                                                                                                                                                      |
| uni9F4A           | 齊         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni9F4B           | 齋         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| uni9F4F           | 齏         | Adjusted the inner 丫 component in 齊 to make consistent with the design of uni4E2B 丫                                                                                                                                 |
| u20779            | 𠝹        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u20EF9            | 𠻹        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u20EF9.MN         | 𠻹        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u20F4C            | 𠽌        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u2107B            | 𡁻        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u2107B.MN         | 𡁻        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u210C1            | 𡃁        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u210C1.MN         | 𡃁        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u217DA            | 𡟚        | Part of jf7000 Naming                                                                                                                                                                                               |
| u21A4B            | 𡩋        | Part of jf7000 Naming                                                                                                                                                                                               |
| u21A4B.MN         | 𡩋        | Part of jf7000 Naming                                                                                                                                                                                               |
| u22CC2            | 𢳂        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u23CB7            | 𣲷        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u23CB7.inherited2 | 𣲷        | Part of jf7000 Cantonese                                                                                                                                                                                            |
| u249DF            | 𤧟        | Part of jf7000 Naming                                                                                                                                                                                               |
| u25562            | 𥕢        | Part of jf7000 Naming                                                                                                                                                                                               |
| u26C21            | 𦰡        | Part of jf7000 Naming                                                                                                                                                                                               |
| u26C21.MN1        | 𦰡        | Part of jf7000 Naming                                                                                                                                                                                               |
| u26C21.MN3        | 𦰡        | Part of jf7000 Naming                                                                                                                                                                                               |
| u26C21.inherited  | 𦰡        | Part of jf7000 Naming                                                                                                                                                                                               |
| u29EF8            | 𩻸        | Part of jf7000 Naming                                                                                                                                                                                               |
| u30EDD.inherited  | 𰻝        | An exception just to have the two-dot 辶 radical for a Simplified Chinese character, by right, u30EDD will just use New Simplified orthography as it is not under the Basic Multilingual Plane.                      |

### Glyphs modified

| Glyph name  | Character | Notes                                                                                                                                                              |
| ----------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| uni568E.MN  | 嚎         | Raised the height of the 口 radical to make it look more consistent with other Adobe-designed JP glyphs in Heavy                                                    |
| uni56BE     | 嚾         | Raised the height of the 口 radical to make it look more consistent with other Adobe-designed JP glyphs, and this is ironically based on an Adobe-designed JP glyph |
| uni5EC4     | 廄         | Minor adjustments to the 几 component in Heavy                                                                                                                      |
| uni63DE.CL1 | 揞         | Adjusted the balance of 音 component                                                                                                                                |
| uni6443     | 摃         | Adjusted the balance of 貢 component in Heavy |
| uni7946.MN2 | 祆         | Redesigned glyph using v2.005 sources due to an internal technical issue                                                                                           |
| u282E2      | 𨋢        | Adjusted the position of the top vertical stroke in 立                                                                                                              |

### Glyphs renamed

| Glyph name                  | Character | Notes                                                                                                                                    |
| --------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| uni7995.MN3 -> uni7995.MN2  | 禕         | The 韋 component with the bottom 㐄 component following JIS2004 version of 牙 is now named under MN2 as per [glyph policy](glyph-policy.md) |
| uni7995.MN2 -> uni7995.alt1 | 禕         | The 韋 component with the JP style is non-standard as per [glyph policy](glyph-policy.md)                                                 |
| uni79A8.MN -> uni79A8.MN2   | 禨         | Because of the Shinjitai 礻 radical, it should be named MN2, not MN (MN1 will retain the traditional 示 radical)                           |

## 2026-04-01 *(v0.006)*

*This update basically has more alternate classic CL/inherited forms included than in other updates, which had been mostly focused on including modern MN forms.*

*For alternate CL forms, it has horizontal variant forms for the 辛 component (covering 3Type Edu + Trad forms), supporting 亥, 龍, 意, 童, 戠, 章, 竟, 競, 帝, 啇, 郎, 朗, 親, 良, 朗/郞 and 音 (not 妾, 旁, 辛 (except for the base character), because they were not commonly seen). A lot of them are borrowed from Chiukong Gothic and adjusted for better proportions. Also includes horizontal stroke variants of 主 and 永, but only the most common characters.*

*In addition, there are modern forms for 害, 臽, 爭, 者 (not all of them for 者 as some characters will be handled in the [Missing JP](/../../tree/main/Sources/Missing-JP-Glyphs) repository instead due to the lack of JP glyphs in the vanilla font) and 屯, and some characters that are better optimised for Chinese (to fix a few component inconsistencies with Adobe-Japan1 characters), for example, the 吳 and 幾 component. Also, a few off-scope characters are included, especially the [taito kanji](https://en.wikipedia.org/wiki/Taito_%28kanji%29) (with the horizontal 龍 version), because nobody has done this before.*

*The glyph list isn't updated for the time being as it is being revamped to make it easier to document changes. There are now more than 1000 unique glyphs (1090 to be exact) in this repository. In addition, a glyph policy document is being written so as to prevent any more unnecessary glyph renames due to not researching properly.*

***UPDATE 2026-04-02:** Forgot uni8C41.CL1 豁 when updating this. Included now.*

### Glyphs added

| Glyph name         | Character    | Notes                                                                                                                                                                                        |
| ------------------ | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni35D6.MN         | 㗖            | Less common HKSCS character. Modified from glyph in [V1 Revival](/../../tree/main/Sources/V1-Revival) repository |
| uni4930.MN         | 䤰            | Less common HKSCS character. Modified from glyph in [V1 Revival](/../../tree/main/Sources/V1-Revival) repository |
| uni4C07.MN         | 䰇            | Less common HKSCS character. Modified from glyph in [V1 Revival](/../../tree/main/Sources/V1-Revival) repository |
| uni4E3B.inherited2 | 主            | Uncommon horizontal stroke variant of 主                                                                                                                                                      |
| uni4EA5.CL1        | 亥            | Horizontal stroke variant of 亥                                                                                                                                                               |
| uni4F4F.inherited2 | 住            | Uncommon horizontal stroke variant of 主                                                                                                                                                      |
| uni507A.JP         | 偺            | Improved version of the Iwata-designed JP glyph                                                                                                                                              |
| uni5104.CL1        | 億            | Horizontal stroke variant of 意                                                                                                                                                               |
| uni523B.CL1        | 刻            | Horizontal stroke variant of 亥                                                                                                                                                               |
| uni5272.MN3        | 割            | Variant where the middle of 害 is 龶 (with the first stroke being a bending 丿 stroke)                                                                                                          |
| uni5433            | 吳            | Variant where the bottom 大 part is connected and the left feet in the 𠃑 stroke is removed in the 吳 component, for Universal Design principles                                               |
| uni54B3.CL1        | 咳            | Horizontal stroke variant of 亥                                                                                                                                                               |
| uni54B4            | 咴            | Forgot to include the default CL form as this character has no JP glyph                                                                                                                      |
| uni5557.MN         | 啗            | Modern variant of 臽, but redesigned to JP-style                                                                                                                                              |
| uni555D            | 啝            | Redesigned the uni555D-CN glyph to make it more JP-like and standardised the position of the 口 radical                                                                                       |
| uni557C.CL1        | 啼            | Horizontal stroke variant of 帝                                                                                                                                                               |
| uni5630            | 嘰            | Unified the look of the 幾 component                                                                                                                                                          |
| uni5678.MN2        | 噸            | Modern version of the 屯 component with the first stroke being a horizontal stroke                                                                                                            |
| uni5678.MN3        | 噸            | Modern version of the 屯 component with the first stroke being a horizontal stroke, and 乚 changed to 𠄌 as a left-side component                                                              |
| uni56E4.MN2        | 囤            | Modern version of the 屯 component with the first stroke being a horizontal stroke                                                                                                            |
| uni5883.CL1        | 境            | Horizontal stroke variant of 竟                                                                                                                                                               |
| uni5A18.CL1        | 娘            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni5A1B            | 娛            | Variant where the bottom 大 part is connected and the left feet in the 𠃑 stroke is removed in the 吳 component, for Universal Design principles                                               |
| uni5B69.CL1        | 孩            | Horizontal stroke variant of 亥                                                                                                                                                               |
| uni5BB3.MN3        | 害            | Variant where the middle of 害 is 龶 (with the first stroke being a bending 丿 stroke)                                                                                                          |
| uni5C10            | 尐            | jf7000 Cantonese character                                                                                                                                                                   |
| uni5C10.MN         | 尐            | jf7000 Cantonese character, modern variant                                                                                                                                                   |
| uni5C6F.MN2        | 屯            | Modern version of the 屯 component with the first stroke being a horizontal stroke, base component                                                                                            |
| uni5D22.MN         | 崢            | Modern variant of 爭, but redesigned to JP-style                                                                                                                                              |
| uni5ECA.CL1        | 廊            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni5ECA.inherited  | 廊            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni61B2.MN3        | 憲            | Variant where the middle of 害 is 龶 (with the first stroke being a bending 丿 stroke)                                                                                                          |
| uni61B6.CL1        | 憶            | Horizontal stroke variant of 意                                                                                                                                                               |
| uni6247.MN2        | 扇            |                                                                                                                                                                                              |
| uni62C4            | 拄            | Redesigned 主 to be more JP-like while keeping the first 丶 drop stroke                                                                                                                        |
| uni6390.MN         | 掐            | Modern variant of 臽, but redesigned to JP-style                                                                                                                                              |
| uni6399.MN         | 掙            | Modern variant of 爭, but redesigned to JP-style                                                                                                                                              |
| uni63B0.inherited2 | 掰            | Variant where the leftmost 手 component has a different form                                                                                                                                  |
| uni6458.CL1        | 摘            | Horizontal stroke variant of 啇                                                                                                                                                               |
| uni649E.CL1        | 撞            | Horizontal stroke variant of 童                                                                                                                                                               |
| uni650F.CL1        | 攏            | Horizontal stroke variant of 龍                                                                                                                                                               |
| uni6575.CL1        | 敵            | Horizontal stroke variant of 啇                                                                                                                                                               |
| uni65C3.MN         | 旃            | jf7000 Naming character                                                                                                                                                                      |
| uni6717.CL1        | 朗            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni6717.inherited  | 朗            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni6717.inherited2 | 朗            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni67F1.inherited2 | 柱            | Uncommon horizontal stroke variant of 主                                                                                                                                                      |
| uni6834.MN         | 栴            | jf7000 Naming character                                                                                                                                                                      |
| uni6838.CL1        | 核            | Horizontal stroke variant of 亥                                                                                                                                                               |
| uni696E.MN         | 楮            |                                                                                                                                                                                              |
| uni6B49.alt1       | 歉            | Classic form but with the strokes of 欠 separated, as a stylistic alternate form                                                                                                              |
| uni6C8C.MN2        | 沌            | Modern version of the 屯 component with the first stroke being a horizontal stroke                                                                                                            |
| uni6CE8.inherited2 | 注            | Uncommon horizontal stroke variant of 主                                                                                                                                                      |
| uni6CF3.CL1        | 泳            | Horizontal stroke variant of 永                                                                                                                                                               |
| uni6D16            | 洖            | Less common Big5 Level 2 character. Also the 吳 component has the bottom 大 part connected and the left feet in the 𠃑 stroke removed, for Universal Design principles                         |
| uni6D6A.CL1        | 浪            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni6DE8.MN         | 淨            | Modern variant of 爭, but redesigned to JP-style                                                                                                                                              |
| uni6EF4.CL1        | 滴            | Horizontal stroke variant of 啇                                                                                                                                                               |
| uni7130.MN         | 焰            | Modern variant of 臽, but redesigned to JP-style                                                                                                                                              |
| uni71C4.MN         | 燄            | Modern variant of 臽, but redesigned to JP-style                                                                                                                                              |
| uni722D.MN         | 爭            | Modern variant of 爭, but redesigned to JP-style. Base component                                                                                                                              |
| uni722F.MN         | 爯            | Uncommon Adobe-Japan1 (Supplement 6) character, for this reason it is off-scope, but included as a base component. It has been redesigned to make it more JP-like while showing modern forms |
| uni72FC.CL1        | 狼            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni7319.MN         | 猙            | Modern variant of 爭, but redesigned to JP-style                                                                                                                                              |
| uni74A3            | 璣            | Unified the look of the 幾 component                                                                                                                                                          |
| uni75B0            | 疰            | Redesigned 主 to be more JP-like while keeping the first 丶 drop stroke                                                                                                                        |
| uni76F9.MN2        | 盹            | Modern version of the 屯 component with the first stroke being a horizontal stroke                                                                                                            |
| uni775C.MN         | 睜            | Modern variant of 爭, but redesigned to JP-style                                                                                                                                              |
| uni7779.MN         | 睹            |                                                                                                                                                                                              |
| uni778E            | 瞎            | Variant where the middle of 害 is 丰 (with the first stroke being a bending 丿 stroke)                                                                                                          |
| uni778E.CL1        | 瞎            | Variant where the middle of 害 is 丯, but does not touch the bottom 口 component                                                                                                                |
| uni778E.MN3        | 瞎            | Variant where the middle of 害 is 龶 (with the first stroke being a bending 丿 stroke)                                                                                                          |
| uni778E.inherited  | 瞎            | Variant where the middle of 害 is 丯, and touches the bottom 口 component                                                                                                                       |
| uni79A8            | 禨            | Less common Big5 Level 2 character; unified the look of the 幾 component                                                                                                                      |
| uni79A8.MN         | 禨            | Less common Big5 Level 2 character; unified the look of the 幾 component, modern 礻 variant                                                                                                    |
| uni7A31.MN         | 稱            | Redesigned uni7A31-CN glyph to make it more JP-like                                                                                                                                          |
| uni7ADD            | 竝            | Less common HKSCS character, modified to change the 立 design so that the third bending stroke does not touch the bottom horizontal stroke.                                                   |
| uni7ADF.CL1        | 竟            | Horizontal stroke variant of 竟                                                                                                                                                               |
| uni7AE0.CL1        | 章            | Horizontal stroke variant of 章                                                                                                                                                               |
| uni7AE5.CL1        | 童            | Horizontal stroke variant of 童                                                                                                                                                               |
| uni7AF6.CL1        | 競            | Horizontal stroke variant of 竞                                                                                                                                                               |
| uni7B8F.MN         | 箏            | Modern variant of 爭, but redesigned to JP-style                                                                                                                                              |
| uni7D14.MN2        | 純            | Modern version of the 屯 component with the first stroke being a horizontal stroke                                                                                                            |
| uni7E16.CL1        | 縖            | Variant where the middle of 害 is 丯, but does not touch the bottom 口 component                                                                                                                |
| uni7E54.CL1        | 織            | Horizontal stroke variant of 戠                                                                                                                                                               |
| uni8077.CL1        | 職            | Horizontal stroke variant of 戠                                                                                                                                                               |
| uni80AB.MN2        | 肫            | Modern version of the 屯 component with the first stroke being a horizontal stroke                                                                                                            |
| uni81FD.MN         | 臽            | Uncommon Adobe-Japan1 (Supplement 5) character. Base component with modern variant, redesigned to JP-style                                                                                   |
| uni826F.CL1        | 良            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni840F.CL1        | 萏            | JP glyph but with split 艹 radical                                                                                                                                                            |
| uni840F.MN         | 萏            | Modern variant of 臽, but redesigned to JP-style                                                                                                                                              |
| uni840F.MN3        | 萏            | Modern variant of 臽, but redesigned to JP-style and with split 艹 radical                                                                                                                     |
| uni8584            | 薄            | Redesigned uni8584-CN glyph to make it more JP-like                                                                                                                                          |
| uni8584.inherited  | 薄            | Redesigned uni8584-CN glyph to make it more JP-like, but with split 艹 radical                                                                                                                |
| uni865E            | 虞            | Outline bugfix in Heavy, also connected the bottom 大 in the 吳 component                                                                                                                      |
| uni86C0            | 蛀            | Redesigned 主 to be more JP-like while keeping the first 丶 drop stroke                                                                                                                        |
| uni8708            | 蜈            | Variant where the bottom 大 part is connected and the left feet in the 𠃑 stroke is removed in the 吳 component, for Universal Design principles                                               |
| uni8768            | 蝨            | Redesigned uni8768-CN glyph to make it more JP-like                                                                                                                                          |
| uni87E3            | 蟣            | Unified the look of the 幾 component                                                                                                                                                          |
| uni89AA.CL1        | 親            | Horizontal stroke variant of 亲                                                                                                                                                               |
| uni8A3B.inherited2 | 註            | Uncommon horizontal stroke variant of 主                                                                                                                                                      |
| uni8A60.CL1        | 詠            | Horizontal stroke variant of 永                                                                                                                                                               |
| uni8A69.MN3        | 詩            | Variant where 寺 follows TW forms but left 言 radical remains JP                                                                                                                               |
| uni8A72.CL1        | 該            | Horizontal stroke variant of 亥                                                                                                                                                               |
| uni8AC2.MN         | 諂            | Modern variant of 臽, but redesigned to JP-style                                                                                                                                              |
| uni8B0A            | 謊            | Only exists to improve the bezier stroke quality of 乚                                                                                                                                        |
| uni8B0A.MN         | 謊            | Variant where 亡 is 匸                                                                                                                                                                         |
| uni8B0A.MN3        | 謊            | Variant where 亡 is 匸 and there is a split 艹 stroke                                                                                                                                           |
| uni8B0A.inherited  | 謊            | Variant where 亡 is 匚 and there is a split 艹 stroke                                                                                                                                           |
| uni8B58.CL1        | 識            | Horizontal stroke variant of 戠                                                                                                                                                               |
| uni8C41 | 豁 | Variant where the middle of 害 is 丰 (with the first stroke being a bending 丿 stroke) |
| uni8C41.CL1 | 豁 | Chiukong Gothic glyph (but using v2.005 sources to match the borrowed glyph). Variant where the middle of 害 is 丯, but does not touch the bottom 口 component |
| uni8C41.MN3        | 豁            | Variant where the middle of 害 is 龶 (with the first stroke being a bending 丿 stroke)                                                                                                          |
| uni8D6D.MN         | 赭            |                                                                                                                                                                                              |
| uni8DEB            | 跫            | Variant where 巩 is ⿹㇈𠂇                                                                                                                                                                      |
| uni8DEB.MN3        | 跫            | Variant where 巩 is ⿹㇈乂 (TW forms), basically an improved version of the uni8DEB-TW glyph                                                                                                     |
| uni8E44.CL1        | 蹄            | Horizontal stroke variant of 帝                                                                                                                                                               |
| uni8E87.MN         | 躇            | Redesigned uni8E87-CN glyph to make it more JP-like                                                                                                                                          |
| uni8E87.MN3        | 躇            | Variant with split 艹 radical and 者 does not have an extra drop stroke                                                                                                                        |
| uni8E87.inherited  | 躇            | Variant with split 艹 radical and 者 has an extra drop stroke                                                                                                                                  |
| uni8F44            | 轄            | Made the 害 component consistent such that 丰 (with the first stroke being a bending 丿 stroke) does not touch the 口 component                                                                  |
| uni8F44.CL1        | 轄            | Made the 害 component consistent such that 丯 does not touch the 口 component                                                                                                                   |
| uni8F44.MN3        | 轄            | Variant where the middle of 害 is 龶 (with the first stroke being a bending 丿 stroke)                                                                                                          |
| uni8F9B            | 辛            | Changed the design of the 辛 component so that the third bending stroke does not touch the bottom horizontal stroke in the top 立 component.                                                   |
| uni8F9B.inherited  | 辛            | Horizontal stroke variant, also following the "original" JP 立 design.                                                                                                                        |
| uni90A6            | 邦            |                                                                                                                                                                                              |
| uni90CE.inherited  | 郎            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni90DE.CL1        | 郞            | Horizontal stroke variant of 良                                                                                                                                                               |
| uni920D.MN2        | 鈍            | Modern version of the 屯 component with the first stroke being a horizontal stroke                                                                                                            |
| uni92D8            | 鋘            | Variant where the bottom 大 part is connected and the left feet in the 𠃑 stroke is removed in the 吳 component, for Universal Design principles                                               |
| uni931A.MN         | 錚            | Modern variant of 爭, but redesigned to JP-style                                                                                                                                              |
| uni937A.MN         | 鍺            |                                                                                                                                                                                              |
| uni93E1.CL1        | 鏡            | Chiukong Gothic glyph (but using v2.005 sources to match the borrowed glyph). Horizontal stroke variant of 竟 |
| uni9416            | 鐖            | Unified the look of the 幾 component                                                                                                                                                          |
| uni9418.CL1        | 鐘            | Horizontal stroke variant of 童                                                                                                                                                               |
| uni94C3            | 铃            | Simplified Chinese character with anachronistic classic forms, by right, it should not exist, but it is part of HKSCS                                                                        |
| uni94C3.MN         | 铃            | Simplified Chinese character with anachronistic TW/HK forms of 令, by right, it should not exist, but it is part of HKSCS                                                                     |
| uni95BB.MN         | 閻            | Modern variant of 臽, but redesigned to JP-style                                                                                                                                              |
| uni9677.MN         | 陷            | Modern variant of 臽, but redesigned to JP-style                                                                                                                                              |
| uni969C.CL1        | 障            | Horizontal stroke variant of 章                                                                                                                                                               |
| uni978F            | 鞏            | Variant where 巩 is ⿹㇈𠂇                                                                                                                                                                      |
| uni978F.MN3        | 鞏            | Variant where 巩 is ⿹㇈乂 (TW forms), basically an improved version of the uni978F-TW glyph                                                                                                     |
| uni97BF            | 鞿            | Unified the look of the 幾 component                                                                                                                                                          |
| uni97F5.CL1        | 韵            | Horizontal stroke variant of 音, variant (and simplified version of) 韻, but it is in Adobe-Japan1 and HKSCS.                                                                                  |
| uni97F5.MN3        | 韵            | Horizontal stroke variant of 音, variant (and simplified version of) 韻, but it is in Adobe-Japan1 and HKSCS.                                                                                  |
| uni97F5.inherited  | 韵            | Horizontal stroke variant of 音, variant (and simplified version of) 韻, but it is in Adobe-Japan1 and HKSCS.                                                                                  |
| uni97FB.CL1        | 韻            | Horizontal stroke variant of 音                                                                                                                                                               |
| uni9813.MN2        | 頓            | Modern version of the 屯 component with the first stroke being a horizontal stroke                                                                                                            |
| uni9813.MN3        | 頓            | Modern version of the 屯 component with the first stroke being a horizontal stroke, and 乚 changed to 𠄌 as a left-side component                                                              |
| uni98EE.alt1       | 飮            | Classic 𩙿 radical with the strokes of 欠 separated, as a stylistic alternate form                                                                                                            |
| uni9921.inherited  | 餡            | Modern variant of 臽, but redesigned to JP-style. Inherited forms prefer this variant, so it has the classic 𩙿 radical.                                                                      |
| uni9942.MN         | 饂            |                                                                                                                                                                                              |
| uni9951            | 饑            | Unified the look of the 幾 component                                                                                                                                                          |
| uni99D0.inherited2 | 駐            | Uncommon horizontal stroke variant of 主                                                                                                                                                      |
| u20EA2             | 𠺢           | jf7000 Cantonese character                                                                                                                                                                   |
| u20EA2.MN          | 𠺢           | jf7000 Cantonese character, modern variant                                                                                                                                                   |
| u21075             | 𡁵           | jf7000 Cantonese character                                                                                                                                                                   |
| u2348D             | 𣒍           | Macao SCS character                                                                                                                                                                          |
| u282E2             | 𨋢           | jf7000 Cantonese character, but with 立 redesigned so that the third bending stroke does not touch the bottom horizontal stroke.                                                              |
| u3106C.CL1         | 𱁬 (⿳雲⿲雲龍雲龖) | Off-scope [taito](https://en.wikipedia.org/wiki/Taito_%28kanji%29) character, with the horizontal stroke version of the 龍 component                                                          |
| u2F8B2 **(CJK Compatibility Ideograph)** | 成 | Redesigned the u2F8B2-JP glyph to match the design of the uni6210 glyph in the [Missing JP](/../../tree/main/Sources/Missing-JP-Glyphs) repository. It is a **CJK Compatibility Ideograph** due to Source Separation Rule, however, it is also mapped to U+6210 in the source and font files. |

### Glyphs modified

| Glyph name        | Character | Notes                                                                                                                                           |
| ----------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| uni3E74           | 㹴         | Slightly and optically adjusted the horizontal stroke in 更 in ExtraLight                                                                        |
| uni4599           | 䖙         | Adjusted the 𠂆 component to make the JP-style detail more prominent                                                                            |
| uni4599.inherited | 䖙         | Adjusted the 𠂆 component to make the JP-style detail more prominent                                                                            |
| uni507A           | 偺         | Improved the proportions of the originally Iwata-designed JP glyph (which the TW glyph is based on) in Heavy                                    |
| uni63B0           | 掰         | Adjusted the left 手 component                                                                                                                   |
| uni65B0.CL1       | 新         | Adjusted (again) the proportions of the horizontal stroke 亲 component                                                                           |
| uni671B.inherited | 望         | Slanted the non-connecting horizontal strokes in the top-right 月 component for better optical design                                            |
| uni89A6.MN        | 覦         | Improved the bezier quality of the 乚 stroke in the right 見 component                                                                            |
| uni9595           | 閕         | Improved the 門 radical design to match Adobe-designed JP glyphs                                                                                 |
| uni9595.JP        | 閕         | Improved the 門 radical design to match Adobe-designed JP glyphs                                                                                 |
| uni95AA           | 閪         | Improved the 門 radical design to match Adobe-designed JP glyphs, and changed the design of 西 so there is a feet on both the left and right side |
| uni968A.MN        | 隊         | Improved the proportions of the right 㒸 component in ExtraLight |
| uni9921.MN        | 餡         | Improve the horizontal stroke stem height consistency of the bottom-right 臼 component                                                           |

### Glyphs renamed

| Glyph name                   | Character | Notes                                                                                                                                                                             |
| ---------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni6050 -> uni6050.MN3       | 恐         | Classic forms are more likely to show ⿹㇈𠂇 for 巩, not ⿹㇈乂 (TW form). Renamed to reflect this and as a result is no longer encoded. |
| uni671B -> uni671B.alt1      | 望         | CL forms of 亡 is 匚, and there is historical evidence of such a form in 望. Renamed to alt1 because the top-right 月 has connected horizontal strokes, and not the Inherited form. |
| uni671B.CL1 -> uni671B       | 望         | CL forms of 亡 is 匚, and there is historical evidence of such a form in 望. It is now the default encoded form.                                                                     |
| uni7B51 -> uni7B51.MN3       | 筑         | Classic forms are more likely to show ⿹㇈𠂇 for 巩, not ⿹㇈乂 (TW form). Renamed to reflect this and as a result is no longer encoded. |
| uni7BC9 -> uni7BC9.MN3       | 築         | Classic forms are more likely to show ⿹㇈𠂇 for 巩, not ⿹㇈乂 (TW form). Renamed to reflect this and as a result is no longer encoded. |
| uni7E16 -> uni7E16.inherited | 縖         | Classic forms show the middle 丰 form with first bending stroke as more prevalent. Renamed the 丯 form (where it touch the 口) to Inherited as a result, so it is no longer encoded. |
| uni7E16.MN -> uni7E16        | 縖         | Classic forms show the middle 丰 form with first bending stroke as more prevalent. Renamed to reflect this finding, so it is now the default encoded form.                         |
| uni9951.MN1 -> uni9951.alt1  | 饑         | The glyph will not be removed for now, but it is not consistent for the bottom part of 幾 to be 戍.                                                                                 |
| uni9951.MN2 -> uni9951.MN    | 饑         | The 幾 component is now made more consistent, so it's renamed to MN to work across multiple modern forms.                                                                          |

### Glyphs removed

| Glyph name        | Character | Reason |
| ----------------- | --------- | ------ |
| uni4E22 | 丢 | Moved to New Simplified repository, as it is a Simplified Chinese character |

## 2026-02-24 *(v0.005)*

*This update adds modern forms for 豕 and its variants, 俞, 真 and 直 components, covering the common character sets. Also some adjustments to existing glyphs, the addition of some Japanese Shinjitai characters and some characters that are better optimised for Traditional Chinese.*

### Glyphs added

| Glyph name         | Character | Notes                                                                                                                                                                                                    |
| ------------------ | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni51A2            | 冢         | Variant where the 丶 stroke crosses two of the 丿 strokes on the left side in 豖                                                                                                                            |
| uni51A2.MN         | 冢         | Variant where the 丶 stroke crosses two of the 丿 strokes on the left side in 豖 and the right side follows CN/TW forms in 豖                                                                                |
| uni51A2.inherited2 | 冢         | Variant where the 丶 stroke crosses one of the 丿 strokes on the left side in 豖                                                                                                                            |
| uni537D.CL2        | 卽         | Variant where 皀 is like 𩙿.                                                                                                                                                                              |
| uni53A9            | 厩         | Variant where 皀 is ⿱白匕 and the middle of 旡 is 𠃊.                                                                                                                                                        |
| uni53A9.CL2a       | 厩         | Variant where where 皀 is like 𩙿 and the middle of 旡 is 𠃊.                                                                                                                                              |
| uni53A9.CL2b       | 厩         | Variant where 皀 is like 𩙿 and the middle of 旡 follows JP/KR forms.                                                                                                                                      |
| uni53A9.MN         | 厩         | Modern variant                                                                                                                                                                                           |
| uni5544            | 啄         | Variant where the 丶 stroke crosses two of the 丿 strokes on the left side in 豖                                                                                                                            |
| uni5544.MN         | 啄         | Variant where the 丶 stroke crosses two of the 丿 strokes on the left side in 豖 and the right side follows CN/TW forms in 豖                                                                                |
| uni5599.MN         | 喙         |                                                                                                                                                                                                          |
| uni55D4.MN         | 嗔         |                                                                                                                                                                                                          |
| uni5605.CL1b       | 嘅         | Variant where 皀 is ⿱白匕 and the middle of 旡 follows JP/KR forms.                                                                                                                                                        |
| uni5605.CL2a       | 嘅         | Variant where where 皀 is like 𩙿 and the middle of 旡 is 𠃊.                                                                                                                                              |
| uni5605.CL2b       | 嘅         | Variant where 皀 is like 𩙿 and the middle of 旡 follows JP/KR forms.                                                                                                                                      |
| uni5605.MN         | 嘅         | Modern variant                                                                                                                                                                                           |
| uni5671.MN         | 噱         |                                                                                                                                                                                                          |
| uni57F4.MN         | 埴         |                                                                                                                                                                                                          |
| uni585A.MN         | 塚         | Variant where the 丶 stroke crosses two of the 丿 strokes on the left side in 豖 and the right side follows CN/TW forms in 豖                                                                                |
| uni586B            | 填         |                                                                                                                                                                                                          |
| uni589C.MN         | 墜         |                                                                                                                                                                                                          |
| uni58D5.MN         | 壕         |                                                                                                                                                                                                          |
| uni59C9            | 姉         | Separated the 亠 and 巾 in 市 so as not to be confused with 巿 (⿻十冂).                                                                                                                                        |
| uni5C88            | 岈         |                                                                                                                                                                                                          |
| uni5D5B            | 嵛         |                                                                                                                                                                                                          |
| uni5D5B.MN         | 嵛         |                                                                                                                                                                                                          |
| uni5E02            | 市         | Separated the 亠 and 巾 in 市 so as not to be confused with 巿 (⿻十冂). Borrowed from Chiukong Gothic.                                                                                                         |
| uni614E            | 慎         |                                                                                                                                                                                                          |
| uni6168.CL2a       | 慨         | Variant where where 皀 is like 𩙿 and the middle of 旡 is 𠃊.                                                                                                                                              |
| uni63C4.MN         | 揄         |                                                                                                                                                                                                          |
| uni6490            | 撐         |                                                                                                                                                                                                          |
| uni65E2            | 既         | Modern variant where the middle of 旡 is 𠃊.                                                                                                                                                              |
| uni65E3            | 旣         | Variant where 皀 is ⿱白匕 and the middle of 旡 is 𠃊.                                                                                                                                                        |
| uni65E3.CL1b       | 旣         | Variant where 皀 is ⿱白匕 and the middle of 旡 follows JP/KR forms.                                                                                                                                          |
| uni65E3.CL2a       | 旣         | Variant where where 皀 is like 𩙿 and the middle of 旡 is 𠃊.                                                                                                                                              |
| uni671B.CL1        | 望         | Variant where 亡 follows JP Kyujitai form.                                                                                                                                                                |
| uni671B.inherited  | 望         | Variant where 亡 follows JP Kyujitai form and the horizontal strokes in 月 do not touch the right.                                                                                                         |
| uni6726.CL1        | 朦         | Variant where the right side follows CN/TW forms in 豕                                                                                                                                                    |
| uni6726.MN         | 朦         | Variant where there is a split 艹 radical and the right side follows CN/TW forms in 豕                                                                                                                     |
| uni6726.MN3        | 朦         | Variant where there is a split 艹 radical and the right side follows JP forms in 豕                                                                                                                        |
| uni6726.inherited  | 朦         | Variant where there is a split 艹 radical, the right side follows JP forms in 豕 and the left 月 radical has the horizontal strokes in 月 do not touch the right (as it is a moon radical, not meat radical) |
| uni6792            | 枒         |                                                                                                                                                                                                          |
| uni690D.MN         | 植         |                                                                                                                                                                                                          |
| uni693D.MN         | 椽         |                                                                                                                                                                                                          |
| uni69D9            | 槙         |                                                                                                                                                                                                          |
| uni6A61.MN         | 橡         |                                                                                                                                                                                                          |
| uni6B39.MN         | 欹         |                                                                                                                                                                                                          |
| uni6B96.MN         | 殖         |                                                                                                                                                                                                          |
| uni6BF9.MN         | 毹         |                                                                                                                                                                                                          |
| uni6DBF.MN         | 涿         | Variant where the 丶 stroke crosses two of the 丿 strokes on the left side in 豖 and the right side follows CN/TW forms in 豖                                                                                |
| uni6DBF.inherited2 | 涿         | Variant where the 丶 stroke crosses one of the 丿 strokes on the left side in 豖                                                                                                                            |
| uni6E1D.MN         | 渝         |                                                                                                                                                                                                          |
| uni6E89            | 溉         | Modern variant where the middle of 旡 is 𠃊.                                                                                                                                                              |
| uni6EC7.MN         | 滇         |                                                                                                                                                                                                          |
| uni6F11            | 漑         | Variant where 皀 is ⿱白匕 and the middle of 旡 is 𠃊.                                                                                                                                                        |
| uni6F11.CL1b       | 漑         | Variant where 皀 is ⿱白匕 and the middle of 旡 follows JP/KR forms.                                                                                                                                          |
| uni6F11.CL2a       | 漑         | Variant where where 皀 is like 𩙿 and the middle of 旡 is 𠃊.                                                                                                                                              |
| uni6F11.CL2b       | 漑         | Variant where 皀 is like 𩙿 and the middle of 旡 follows JP/KR forms. Only to fix the 乚 bezier stroke quality.                                                                                             |
| uni6FDB.MN         | 濛         | Variant where the right side follows CN/TW forms in 豕                                                                                                                                                    |
| uni6FDB.MN3        | 濛         | Variant where there is a split 艹 radical and the right side follows CN/TW forms in 豕                                                                                                                     |
| uni6FDB.inherited  | 濛         | Variant where there is a split 艹 radical and the right side follows JP forms in 豕                                                                                                                        |
| uni6FE0.MN         | 濠         |                                                                                                                                                                                                          |
| uni719C            | 熜         | Less common Big5 Level 2 character                                                                                                                                                                       |
| uni719C.JP         | 熜         |                                                                                                                                                                                                          |
| uni71E7.MN         | 燧         |                                                                                                                                                                                                          |
| uni72BD.JP         | 犽         |                                                                                                                                                                                                          |
| uni731C.MN         | 猜         | Fix design issue with uni731CuE0101-JP glyph                                                                                                                                                             |
| uni740A            | 琊         |                                                                                                                                                                                                          |
| uni7422            | 琢         | Variant where the 丶 stroke crosses two of the 丿 strokes on the left side in 豖                                                                                                                            |
| uni7422.MN         | 琢         | Variant where the 丶 stroke crosses two of the 丿 strokes on the left side in 豖 and the right side follows CN/TW forms in 豖                                                                                |
| uni745C.MN         | 瑜         |                                                                                                                                                                                                          |
| uni7471.MN         | 瑱         |                                                                                                                                                                                                          |
| uni74A9.MN         | 璩         |                                                                                                                                                                                                          |
| uni7609.MN         | 瘉         |                                                                                                                                                                                                          |
| uni778B.MN         | 瞋         |                                                                                                                                                                                                          |
| uni77C7.MN         | 矇         | Variant where the right side follows CN/TW forms in 豕                                                                                                                                                    |
| uni77C7.MN3        | 矇         | Variant where there is a split 艹 radical and the right side follows CN/TW forms in 豕                                                                                                                     |
| uni77C7.inherited  | 矇         | Variant where there is a split 艹 radical and the right side follows JP forms in 豕                                                                                                                        |
| uni77D7.MN         | 矗         |                                                                                                                                                                                                          |
| uni7A39.MN         | 稹         |                                                                                                                                                                                                          |
| uni7AAC.MN         | 窬         |                                                                                                                                                                                                          |
| uni7BC6.MN         | 篆         |                                                                                                                                                                                                          |
| uni7CA2.MN         | 粢         |                                                                                                                                                                                                          |
| uni7CF9            | 糹         |                                                                                                                                                                                                          |
| uni7CF9.alt1       | 糹         | An uncommon variant of the 糹 glyph, found in old woodblock prints.                                                                                                                                       |
| uni7E01.MN         | 縁         | Japanese shinjitai character found in jf7000 Japan.                                                                                                                                                      |
| uni7F6E.MN         | 置         |                                                                                                                                                                                                          |
| uni80B7            | 肷         |                                                                                                                                                                                                          |
| uni80B7.MN         | 肷         |                                                                                                                                                                                                          |
| uni8167.MN         | 腧         |                                                                                                                                                                                                          |
| uni83B0            | 莰         |                                                                                                                                                                                                          |
| uni83B0.MN         | 莰         | Variant where 欠 is separated.                                                                                                                                                                            |
| uni83B0.MN3        | 莰         | Variant where there is a split 艹 radical and 欠 is separated.                                                                                                                                             |
| uni83B0.inherited  | 莰         | Variant where there is a split 艹 radical.                                                                                                                                                                |
| uni869C            | 蚜         |                                                                                                                                                                                                          |
| uni8753.MN         | 蝓         |                                                                                                                                                                                                          |
| uni87CC            | 蟌         | Less common Big5 Level 2 character                                                                                                                                                                       |
| uni87CC.JP         | 蟌         |                                                                                                                                                                                                          |
| uni87D3            | 蟓         |                                                                                                                                                                                                          |
| uni87D3.MN         | 蟓         | Variant where the right side follows CN/TW forms in 象                                                                                                                                                    |
| uni8813.MN         | 蠓         | Variant where the right side follows CN/TW forms in 豕                                                                                                                                                    |
| uni8813.MN3        | 蠓         | Variant where there is a split 艹 radical and the right side follows CN/TW forms in 豕                                                                                                                     |
| uni8813.inherited  | 蠓         | Variant where there is a split 艹 radical and the right side follows JP forms in 豕                                                                                                                        |
| uni8814.MN         | 蠔         |                                                                                                                                                                                                          |
| uni8821.MN         | 蠡         |                                                                                                                                                                                                          |
| uni8915.MN         | 褕         |                                                                                                                                                                                                          |
| uni89A6.MN         | 覦         |                                                                                                                                                                                                          |
| uni8B25            | 謥         | Less common Big5 Level 2 character                                                                                                                                                                       |
| uni8B25.JP         | 謥         |                                                                                                                                                                                                          |
| uni8C3F.MN         | 谿         |                                                                                                                                                                                                          |
| uni8C61.MN         | 象         |                                                                                                                                                                                                          |
| uni8C62.MN         | 豢         |                                                                                                                                                                                                          |
| uni8C6B.MN         | 豫         |                                                                                                                                                                                                          |
| uni8D91.MN         | 趑         |                                                                                                                                                                                                          |
| uni8E30.MN         | 踰         |                                                                                                                                                                                                          |
| uni8FBA            | 辺         | Japanese shinjitai character found in jf7000 Japan.                                                                                                                                                      |
| uni8FE9            | 迩         | Japanese shinjitai character found in jf7000 Japan (but using the Chinese version of 尔).                                                                                                                 |
| uni8FE9.MN         | 迩         | Japanese shinjitai character found in jf7000 Japan (but using the Chinese version of 尔 where the two parts are separated).                                                                               |
| uni9012            | 递         |                                                                                                                                                                                                          |
| uni9013            | 逓         | Japanese shinjitai character found in jf7000 Japan.                                                                                                                                                      |
| uni901E            | 逞         |                                                                                                                                                                                                          |
| uni9045            | 遅         | Japanese shinjitai character found in jf7000 Japan.                                                                                                                                                      |
| uni9065            | 遥         | Japanese shinjitai character found in jf7000 Japan (but using the Simplified Chinese version of 䍃).                                                                                                      |
| uni9065.alt1       | 遥         | Japanese shinjitai character found in jf7000 Japan (using the Japanese version of 䍃).                                                                                                                    |
| uni907D.MN         | 遽         |                                                                                                                                                                                                          |
| uni9083            | 邃         |                                                                                                                                                                                                          |
| uni90BB            | 邻         | Simplified Chinese character with anachronistic classic forms (part of HKSCS)                                                                                                                       |
| uni90BB.MN         | 邻         | Simplified Chinese character with modern TC forms (part of HKSCS)                                                                                                                                        |
| uni9341            | 鍁         |                                                                                                                                                                                                          |
| uni9341.MN         | 鍁         |                                                                                                                                                                                                          |
| uni93AE            | 鎮         |                                                                                                                                                                                                          |
| uni95D0.MN         | 闐         |                                                                                                                                                                                                          |
| uni968F            | 随         | Japanese shinjitai character found in jf7000 Japan.                                                                                                                                                      |
| uni985B            | 顛         |                                                                                                                                                                                                          |
| uni9AC4            | 髄         | Japanese shinjitai character found in jf7000 Japan.                                                                                                                                                      |

### Glyphs modified

| Glyph name        | Character | Notes                                                                      |
| ----------------- | --------- | -------------------------------------------------------------------------- |
| uni671B           | 望         | Improved proportions of the bottom 𡈼 component                            |
| uni6AAC.MN        | 檬         | Adjusted proportion of the 豕 component                                     |
| uni6AAC.MN3       | 檬         | Adjusted proportions of the split 艹 radical and the 豕 component            |
| uni6AAC.inherited | 檬         | Adjusted proportion of the split 艹 radical                                 |
| uni72BD           | 犽         | Improved design of the right 牙 component                                   |
| uni7F7E.MN        | 罾         | Adjusted the top 罒 component                                               |
| uni900D.MN        | 逍         | Adjusted the 肖 component                                                   |
| uni9010.inherited | 逐         | Improved design of the 豕 component in ExtraLight                           |
| uni93B3           | 鎳         | Improved the design of the right 臬 component referencing similar JP glyphs |

### Glyphs renamed

| Glyph name        | Character | Reason |
| ----------------- | --------- | ------ |
| *uni6F17\.CL1* -> **uni6F17\.JP** | 漗 | It is likely that the 夊 component in 悤 within this glyph occurs in typefaces of Japanese origin and is not commonly found in old Chinese typefaces. |
| *uni9595\.CL1* -> **uni9595\.JP** | 閕 | It is likely that the 牙 component (JIS90 form) within this glyph occurs in typefaces of Japanese origin and is not commonly found in old Chinese typefaces. |

## 2026-01-16 *(v0.004)*

*This is another major update, covering the custom characters added in GenKiGothic 2.100 (mostly modern forms), improving their glyph quality to not use CN/TW shapes as the base for some characters, along with new characters that are in the 3Type Educational Basic list (converted to Traditional by yours truly), improving their glyph quality by using/referencing JP glyphs as a base wherever possible. All those are considered the more urgently needed characters.*

*It also adds a few common use (Big5 Level 1) characters that v0.003 missed, for which they do not have a JP glyph. And finally added modern forms for the 欠/尔 and 令 components covering the jf7000 base and Big5 L1 character sets, and the 豕 component covering the 3Type Educational 1 list (converted to Traditional).*

*A few maintenance works have also been done on existing glyphs.*

### Glyphs added

| Glyph name         | Character | Notes                                                                                                                                                                                          |
| ------------------ | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni3A90            | 㪐         |                                                                                                                                                                                                |
| uni3B39            | 㬹         |                                                                                                                                                                                                |
| uni3B39.MN         | 㬹         |                                                                                                                                                                                                |
| uni40D7            | 䃗         |                                                                                                                                                                                                |
| uni41F6            | 䇶         |                                                                                                                                                                                                |
| uni4599            | 䖙         |                                                                                                                                                                                                |
| uni4599.JP         | 䖙         |                                                                                                                                                                                                |
| uni4599.inherited  | 䖙         |                                                                                                                                                                                                |
| uni48A2            | 䢢         |                                                                                                                                                                                                |
| uni4BCB            | 䯋         |                                                                                                                                                                                                |
| uni4E22            | 丢         | Simplified Chinese character, but also a variant character of U+4E1F 丟 and is the form used in GenKiGothic TC (丹). It will be temporarily put here until the *New Simplified* repository is updated. |
| uni4E82.MN         | 亂         |                                                                                                                                                                                                |
| uni4EE4.MN         | 令         |                                                                                                                                                                                                |
| uni4F28            | 伨         |                                                                                                                                                                                                |
| uni4F28.inherited  | 伨         | Improved version of the uni4F28-TW glyph in SHS                                                                                                                                                |
| uni4F36.MN         | 伶         |                                                                                                                                                                                                |
| uni4F60.MN         | 你         |                                                                                                                                                                                                |
| uni4FDE            | 俞         |                                                                                                                                                                                                |
| uni503C            | 值         |                                                                                                                                                                                                |
| uni5077            | 偷         |                                                                                                                                                                                                |
| uni51B7.MN         | 冷         |                                                                                                                                                                                                |
| uni53EB.MN         | 叫         |                                                                                                                                                                                                |
| uni53F6            | 叶         |                                                                                                                                                                                                |
| uni5416            | 吖         |                                                                                                                                                                                                |
| uni5439.MN         | 吹         |                                                                                                                                                                                                |
| uni5464.MN         | 呤         |                                                                                                                                                                                                |
| uni546F.MN         | 呯         |                                                                                                                                                                                                |
| uni5493.alt1       | 咓         |                                                                                                                                                                                                |
| uni5493.inherited  | 咓         |                                                                                                                                                                                                |
| uni54A8.MN         | 咨         |                                                                                                                                                                                                |
| uni54E5.MN         | 哥         |                                                                                                                                                                                                |
| uni559A            | 喚         | Made the design and composition of the 奐 component consistent as Adobe-Japan1 records between this component are not consistent                                                                |
| uni559A.MN2        | 喚         |                                                                                                                                                                                                |
| uni55BA            | 喺         |                                                                                                                                                                                                |
| uni55FD.MN         | 嗽         |                                                                                                                                                                                                |
| uni561F.MN         | 嘟         |                                                                                                                                                                                                |
| uni5658.MN         | 噘         |                                                                                                                                                                                                |
| uni568E.MN         | 嚎         |                                                                                                                                                                                                |
| uni56AE.MN         | 嚮         |                                                                                                                                                                                                |
| uni56F9.MN         | 囹         |                                                                                                                                                                                                |
| uni5712.inherited  | 園         |                                                                                                                                                                                                |
| uni574E.MN         | 坎         |                                                                                                                                                                                                |
| uni57BA.MN         | 垺         |                                                                                                                                                                                                |
| uni5929.MN         | 天         |                                                                                                                                                                                                |
| uni5950            | 奐         | Temporary bugfix for the middle 儿 component not fully connecting in the right 奐 component |
| uni5950.MN2        | 奐         |                                                                                                                                                                                                |
| uni595A.MN         | 奚         |                                                                                                                                                                                                |
| uni595C            | 奜         | Less common Big5 Level 2 character                                                                                                                                                             |
| uni59B3.MN         | 妳         |                                                                                                                                                                                                |
| uni59FF.MN         | 姿         |                                                                                                                                                                                                |
| uni5BE5.MN2        | 寥         |                                                                                                                                                                                                |
| uni5BF3.MN         | 寳         |                                                                                                                                                                                                |
| uni5CAD.MN         | 岭         |                                                                                                                                                                                                |
| uni5D01.MN         | 崁         |                                                                                                                                                                                                |
| uni5D94.MN         | 嶔         |                                                                                                                                                                                                |
| uni5DBA.MN         | 嶺         |                                                                                                                                                                                                |
| uni5DD4            | 巔         |                                                                                                                                                                                                |
| uni5ED6.MN2        | 廖         |                                                                                                                                                                                                |
| uni5FAE            | 微         |                                                                                                                                                                                                |
| uni601C.MN         | 怜         |                                                                                                                                                                                                |
| uni6050            | 恐         |                                                                                                                                                                                                |
| uni6063.MN         | 恣         |                                                                                                                                                                                                |
| uni60A8.MN         | 您         |                                                                                                                                                                                                |
| uni611F.MN3        | 感         |                                                                                                                                                                                                |
| uni617E.MN         | 慾         |                                                                                                                                                                                                |
| uni61F8.MN         | 懸         |                                                                                                                                                                                                |
| uni61FF.MN         | 懿         |                                                                                                                                                                                                |
| uni6233.MN2        | 戳         |                                                                                                                                                                                                |
| uni62CE.MN         | 拎         |                                                                                                                                                                                                |
| uni6380.MN         | 掀         |                                                                                                                                                                                                |
| uni63DB.MN2        | 換         |                                                                                                                                                                                                |
| uni64A2            | 撢         | Minor adjustment to the uni64A2-CN glyph to tweak the left 扌 radical to a more JP-like design. uni64A2.CL1 (⿰扌⿱襾早) has also been updated. |
| uni64B3.MN         | 撳         |                                                                                                                                                                                                |
| uni64DA.MN         | 據         |                                                                                                                                                                                                |
| uni6624.MN         | 昤         |                                                                                                                                                                                                |
| uni66DC.MN2        | 曜         |                                                                                                                                                                                                |
| uni671B            | 望         |                                                                                                                                                                                                |
| uni67C3.MN         | 柃         | Less common Big5 Level 2 character                                                                                                                                                             |
| uni6AAC.MN         | 檬         |                                                                                                                                                                                                |
| uni6AAC.MN3        | 檬         |                                                                                                                                                                                                |
| uni6AAC.inherited  | 檬         |                                                                                                                                                                                                |
| uni6ADE.MN         | 櫞         |                                                                                                                                                                                                |
| uni6B20.MN         | 欠         |                                                                                                                                                                                                |
| uni6B21.MN         | 次         |                                                                                                                                                                                                |
| uni6B23.MN         | 欣         |                                                                                                                                                                                                |
| uni6B32.MN         | 欲         |                                                                                                                                                                                                |
| uni6B37.MN         | 欷         |                                                                                                                                                                                                |
| uni6B38.MN         | 欸         |                                                                                                                                                                                                |
| uni6B3A.MN         | 欺         |                                                                                                                                                                                                |
| uni6B3D.MN         | 欽         |                                                                                                                                                                                                |
| uni6B3E.MN         | 款         |                                                                                                                                                                                                |
| uni6B43.MN         | 歃         |                                                                                                                                                                                                |
| uni6B46.CL1        | 歆         |                                                                                                                                                                                                |
| uni6B46.MN         | 歆         |                                                                                                                                                                                                |
| uni6B46.alt1       | 歆         |                                                                                                                                                                                                |
| uni6B47.MN         | 歇         |                                                                                                                                                                                                |
| uni6B49.MN         | 歉         |                                                                                                                                                                                                |
| uni6B4C.MN         | 歌         |                                                                                                                                                                                                |
| uni6B4C.inherited2 | 歌         |                                                                                                                                                                                                |
| uni6B4E.MN         | 歎         |                                                                                                                                                                                                |
| uni6B50.MN1        | 歐         |                                                                                                                                                                                                |
| uni6B50.MN3        | 歐         |                                                                                                                                                                                                |
| uni6B50.inherited  | 歐         |                                                                                                                                                                                                |
| uni6B59.MN1        | 歙         |                                                                                                                                                                                                |
| uni6B59.MN2        | 歙         |                                                                                                                                                                                                |
| uni6B5B.MN         | 歛         |                                                                                                                                                                                                |
| uni6B5F.MN         | 歟         |                                                                                                                                                                                                |
| uni6CE0.MN         | 泠         |                                                                                                                                                                                                |
| uni6E19            | 渙         | Made the design and composition of the 奐 component consistent as Adobe-Japan1 records between this component are not consistent                                                                |
| uni6E19.MN2        | 渙         |                                                                                                                                                                                                |
| uni6E60            | 湠         |                                                                                                                                                                                                |
| uni6EAA.MN         | 溪         |                                                                                                                                                                                                |
| uni6F31.MN         | 漱         |                                                                                                                                                                                                |
| uni6FAA.MN         | 澪         |                                                                                                                                                                                                |
| uni6FC2.MN         | 濂         |                                                                                                                                                                                                |
| uni708A.MN         | 炊         |                                                                                                                                                                                                |
| uni7165            | 煥         | Temporary bugfix for the middle 儿 component not fully connecting in the right 奐 component, and some outline poking issues on the top of that component |
| uni7165.MN2        | 煥         |                                                                                                                                                                                                |
| uni73B2.MN         | 玲         |                                                                                                                                                                                                |
| uni746F.MN         | 瑯         |                                                                                                                                                                                                |
| uni74F4.MN         | 瓴         |                                                                                                                                                                                                |
| uni74F7.MN         | 瓷         |                                                                                                                                                                                                |
| uni74F7.alt1       | 瓷         |                                                                                                                                                                                                |
| uni74F7.inherited  | 瓷         |                                                                                                                                                                                                |
| uni75DF.MN         | 痟         |                                                                                                                                                                                                |
| uni7600            | 瘀         |                                                                                                                                                                                                |
| uni7613            | 瘓         | Made the design and composition of the 奐 component consistent as Adobe-Japan1 records between this component are not consistent                                                                |
| uni7613.MN2        | 瘓         |                                                                                                                                                                                                |
| uni766E.MN         | 癮         |                                                                                                                                                                                                |
| uni7672.MN         | 癲         |                                                                                                                                                                                                |
| uni76DC.MN         | 盜         |                                                                                                                                                                                                |
| uni76F4.MN         | 直         |                                                                                                                                                                                                |
| uni771F            | 真         |                                                                                                                                                                                                |
| uni780D.MN         | 砍         |                                                                                                                                                                                                |
| uni781B            | 砛         |                                                                                                                                                                                                |
| uni78B3            | 碳         |                                                                                                                                                                                                |
| uni793D.MN2        | 礽         |                                                                                                                                                                                                |
| uni7942.MN2        | 祂         |                                                                                                                                                                                                |
| uni7946.MN1        | 祆         |                                                                                                                                                                                                |
| uni7946.MN2        | 祆         |                                                                                                                                                                                                |
| uni7953.MN2        | 祓         |                                                                                                                                                                                                |
| uni7955.MN2        | 祕         |                                                                                                                                                                                                |
| uni7957.MN2        | 祗         |                                                                                                                                                                                                |
| uni795A.MN2        | 祚         |                                                                                                                                                                                                |
| uni795B.MN2        | 祛         |                                                                                                                                                                                                |
| uni7960.MN2        | 祠         |                                                                                                                                                                                                |
| uni7962            | 祢         | Proportional adjustment to the Iwata-designed uni7962-KR glyph |
| uni7962.MN1        | 祢         |                                                                                                                                                                                                |
| uni7962.MN2        | 祢         |                                                                                                                                                                                                |
| uni797A.MN2        | 祺         |                                                                                                                                                                                                |
| uni797F.MN2        | 祿         |                                                                                                                                                                                                |
| uni7995.MN2        | 禕         |                                                                                                                                                                                                |
| uni7995.MN3        | 禕         |                                                                                                                                                                                                |
| uni7995.inherited  | 禕         |                                                                                                                                                                                                |
| uni799B.MN1        | 禛         |                                                                                                                                                                                                |
| uni799B.MN2        | 禛         |                                                                                                                                                                                                |
| uni79B3.MN2        | 禳         |                                                                                                                                                                                                |
| uni7A69.MN         | 穩         |                                                                                                                                                                                                |
| uni7A97            | 窗         |                                                                                                                                                                                                |
| uni7B51            | 筑         |                                                                                                                                                                                                |
| uni7BC9            | 築         |                                                                                                                                                                                                |
| uni7CFE.MN         | 糾         |                                                                                                                                                                                                |
| uni7D81            | 綁         |                                                                                                                                                                                                |
| uni7D81.CL1        | 綁         |                                                                                                                                                                                                |
| uni7D81.MN         | 綁         |                                                                                                                                                                                                |
| uni7D8F.MN         | 綏         |                                                                                                                                                                                                |
| uni7DB5.MN         | 綵         |                                                                                                                                                                                                |
| uni7DE3.MN         | 緣         |                                                                                                                                                                                                |
| uni7E16.MN3        | 縖         |                                                                                                                                                                                                |
| uni7E1D.MN         | 縝         |                                                                                                                                                                                                |
| uni7E23.MN         | 縣         |                                                                                                                                                                                                |
| uni7E46.MN2        | 繆         |                                                                                                                                                                                                |
| uni7F9A.MN         | 羚         |                                                                                                                                                                                                |
| uni7FA8.MN         | 羨         |                                                                                                                                                                                                |
| uni7FCA.MN2        | 翊         |                                                                                                                                                                                                |
| uni7FCE.MN1        | 翎         |                                                                                                                                                                                                |
| uni7FCE.MN2        | 翎         |                                                                                                                                                                                                |
| uni7FCF.MN2        | 翏         | Less common Big5 Level 2 character, but for consistency sake, the component itself is included                                                                                                 |
| uni7FD5.MN2        | 翕         |                                                                                                                                                                                                |
| uni7FDF.MN2        | 翟         |                                                                                                                                                                                                |
| uni8000.MN2        | 耀         |                                                                                                                                                                                                |
| uni8046.MN         | 聆         |                                                                                                                                                                                                |
| uni80A8.MN         | 肨         |                                                                                                                                                                                                |
| uni818E.MN         | 膎         |                                                                                                                                                                                                |
| uni81A0.MN2        | 膠         |                                                                                                                                                                                                |
| uni82A1.MN         | 芡         |                                                                                                                                                                                                |
| uni82A1.MN3        | 芡         |                                                                                                                                                                                                |
| uni82A1.inherited  | 芡         |                                                                                                                                                                                                |
| uni82D3.MN         | 苓         |                                                                                                                                                                                                |
| uni82D3.MN3        | 苓         |                                                                                                                                                                                                |
| uni82D3.inherited  | 苓         |                                                                                                                                                                                                |
| uni8328.MN         | 茨         |                                                                                                                                                                                                |
| uni8328.MN3        | 茨         |                                                                                                                                                                                                |
| uni8328.inherited  | 茨         |                                                                                                                                                                                                |
| uni833F            | 茿         |                                                                                                                                                                                                |
| uni833F.CL2        | 茿         |                                                                                                                                                                                                |
| uni833F.MN3        | 茿         |                                                                                                                                                                                                |
| uni83F8            | 菸         |                                                                                                                                                                                                |
| uni83F8.inherited  | 菸         |                                                                                                                                                                                                |
| uni8499.MN         | 蒙         |                                                                                                                                                                                                |
| uni8499.MN3        | 蒙         |                                                                                                                                                                                                |
| uni8499.inherited  | 蒙         |                                                                                                                                                                                                |
| uni84FC.MN2        | 蓼         |                                                                                                                                                                                                |
| uni84FC.MN3        | 蓼         |                                                                                                                                                                                                |
| uni84FC.inherited  | 蓼         |                                                                                                                                                                                                |
| uni86C9.MN         | 蛉         |                                                                                                                                                                                                |
| uni8755.MN         | 蝕         |                                                                                                                                                                                                |
| uni8782.MN         | 螂         |                                                                                                                                                                                                |
| uni880D.MN         | 蠍         |                                                                                                                                                                                                |
| uni885B.inherited  | 衛         |                                                                                                                                                                                                |
| uni88A2.MN         | 袢         | Less common Big5 Level 2 character, but included as a custom TW (月) glyph in GenKiGothic v2.100 |
| uni891A.MN         | 褚         |                                                                                                                                                                                                |
| uni8936.MN2        | 褶         |                                                                                                                                                                                                |
| uni8988.MN         | 覈         |                                                                                                                                                                                                |
| uni8A1B.MN         | 訛         |                                                                                                                                                                                                |
| uni8A45.MN         | 詅         | Less common Big5 Level 2 character, but part of jf7000 Naming                                                                                                                                  |
| uni8A61.MN2        | 詡         |                                                                                                                                                                                                |
| uni8ACD.MN         | 諍         |                                                                                                                                                                                                |
| uni8AEE.MN         | 諮         |                                                                                                                                                                                                |
| uni8C55.MN         | 豕         |                                                                                                                                                                                                |
| uni8C5A.MN         | 豚         |                                                                                                                                                                                                |
| uni8C6A.MN         | 豪         |                                                                                                                                                                                                |
| uni8C6C.MN         | 豬         |                                                                                                                                                                                                |
| uni8CC7.MN         | 資         |                                                                                                                                                                                                |
| uni8DD8            | 跘         | Less common Big5 Level 2 character, but included as a custom TC (丹) glyph in GenKiGothic v2.100 |
| uni8DD8.MN         | 跘         | Improved version of the uni8DD8-CN glyph in SHS                                                                                                                                                |
| uni8DE6            | 跦         |                                                                                                                                                                                                |
| uni8E4A.MN         | 蹊         |                                                                                                                                                                                                |
| uni8E8D.MN2        | 躍         |                                                                                                                                                                                                |
| uni8EBA            | 躺         |                                                                                                                                                                                                |
| uni8EDF.MN         | 軟         |                                                                                                                                                                                                |
| uni8FAD.MN         | 辭         |                                                                                                                                                                                                |
| uni8FD3            | 迓         |                                                                                                                                                                                                |
| uni9001.MN         | 送         |                                                                                                                                                                                                |
| uni900D.MN         | 逍         |                                                                                                                                                                                                |
| uni9010.inherited  | 逐         |                                                                                                                                                                                                |
| uni903E.MN         | 逾         |                                                                                                                                                                                                |
| uni9042.MN         | 遂         |                                                                                                                                                                                                |
| uni9060.inherited  | 遠         |                                                                                                                                                                                                |
| uni9062.MN1        | 遢         |                                                                                                                                                                                                |
| uni9062.MN2        | 遢         |                                                                                                                                                                                                |
| uni9062.MN3        | 遢         |                                                                                                                                                                                                |
| uni906F.MN         | 遯         |                                                                                                                                                                                                |
| uni9075.MN         | 遵         |                                                                                                                                                                                                |
| uni9084.inherited  | 還         |                                                                                                                                                                                                |
| uni9234.MN         | 鈴         |                                                                                                                                                                                                |
| uni942E.MN         | 鐮         |                                                                                                                                                                                                |
| uni968A.MN         | 隊         |                                                                                                                                                                                                |
| uni96B1.MN         | 隱         |                                                                                                                                                                                                |
| uni96DE.MN         | 雞         |                                                                                                                                                                                                |
| uni96F6.MN         | 零         |                                                                                                                                                                                                |
| uni975B.MN         | 靛         |                                                                                                                                                                                                |
| uni97FF.MN         | 響         |                                                                                                                                                                                                |
| uni9818.MN         | 領         |                                                                                                                                                                                                |
| uni9A5F.MN         | 驟         |                                                                                                                                                                                                |
| uni9D12.MN         | 鴒         |                                                                                                                                                                                                |
| uni9DC4.MN         | 鷄         |                                                                                                                                                                                                |
| uni9F61.MN         | 齡         |                                                                                                                                                                                                |

### Glyphs modified

| Glyph name        | Character | Notes                                                                                                                                                                                                                                                  |
| ----------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| uni4E2B           | 丫         | Tweaked curvature of strokes so that they are not too unnaturally curvy compared with the design of Adobe-designed JP glyphs                                                                                                                           |
| uni54B4.MN        | 咴         | No visual change to the glyph, only optimised the number of nodes in the 火 component to remove an erroneous middle node at the top (which is for some reason a relic of the Source Han Sans internal smart component system when originally developed) |
| uni54D6           | 哖         | Adjusted proportions of components                                                                                                                                                                                                                     |
| uni551E           | 唞         | Tweaked/Reverted the angle of the drop strokes in the rightmost 斗 component to the original Chiron HK version. |
| uni5AD8           | 嫘         | Adjusted proportions of components                                                                                                                                                                                                                     |
| uni64A2.CL1       | 撢         | Changed left CN 扌 radical to JP-style                                                                                                                                                                                                                  |
| uni6757           | 杗         | Optically tweaked the glyph                                                                                                                                                                                                                            |
| uni6757.MN        | 杗         | Optically tweaked the glyph                                                                                                                                                                                                                            |
| uni6B5C           | 歜         | No visual change to the glyph, only optimised the number of nodes in the 欠 component to remove an erroneous middle node at the top (which is for some reason a relic of the Source Han Sans internal smart component system when originally developed) |
| uni6B5C.MN        | 歜         | No visual change to the glyph, only optimised the number of nodes in the 欠 component to remove an erroneous middle node at the top (which is for some reason a relic of the Source Han Sans internal smart component system when originally developed) |
| uni6B61.MN1       | 歡         | No visual change to the glyph, only optimised the number of nodes in the 欠 component to remove an erroneous middle node at the top (which is for some reason a relic of the Source Han Sans internal smart component system when originally developed) |
| uni6B61.MN2       | 歡         | No visual change to the glyph, only optimised the number of nodes in the 欠 component to remove an erroneous middle node at the top (which is for some reason a relic of the Source Han Sans internal smart component system when originally developed) |
| uni6B61.inherited | 歡         | No visual change to the glyph, only optimised the number of nodes in the 欠 component to remove an erroneous middle node at the top (which is for some reason a relic of the Source Han Sans internal smart component system when originally developed) |
| uni7684           | 的         | Redo uni7684uE0101-JP glyph to match CN proportions while keeping JP design.                                                                                                                                                                           |
| uni7785           | 瞅         | No visual change to the glyph, only optimised the number of nodes in the 火 component to remove an erroneous middle node at the top (which is for some reason a relic of the Source Han Sans internal smart component system when originally developed) |
| uni7A4B.MN2       | 穋         | Adjusted proportions of components (along with renaming uni7A4B to uni7A4B.MN2)                                                                                                                                                                        |
| uni8A7C.MN        | 詼         | Adjusted bottom right 火 component                                                                                                                                                                                                                      |
| uni8E2D.MN        | 踭         | Adjusted 爭 component to be more in line with Adobe-designed JP glyphs                                                                                                                                                                                  |
| uni9109           | 鄉         | Adjusted the middle 良 component for better balance                                                                                                                                                                                                     |
| uni98F2.MN        | 飲         | No visual change to the glyph, only optimised the number of nodes in the 欠 component to remove an erroneous middle node at the top (which is for some reason a relic of the Source Han Sans internal smart component system when originally developed) |
| uni9957.MN        | 饗         | Adjusted the middle 良 component in the top 鄉 component for better balance                                                                                                                                                                              |

### Glyphs renamed

| Glyph name        | Character | Reason |
| ----------------- | --------- | ------ |
| *uni7A4B\.MN* -> **uni7A4B.MN2** | 穋 | Glyph name does not follow naming conventions in this repository. Corrected to MN2. |
| *uni8FCC* -> **uni8FCC.CL1** | 迌 | Apparently with the exception of 月 itself, the horizontal strokes are joined for most of the characters with the 月 component in most non-inherited classical orthography fonts. Renamed to reflect this change so it is now an alternate classical form to uni8FCC, which means it is now unencoded. |
| *uni8FCC\.MN* -> **uni8FCC** | 迌 | Apparently with the exception of 月 itself, the horizontal strokes are joined for most of the characters with the 月 component in most non-inherited classical orthography fonts. Renamed to reflect this change so it becomes the default glyph for both CL and MN forms. |

## 2025-11-25 *(v0.003)*

*This is a big update supporting almost all of the characters in the jf7000 base character set that do not have a JP glyph in Source Han Sans, with improved glyph quality compared to using the default CN-style design (even if the default glyphs can technically look okay for classical orthography use). Classic and (most) modern forms are covered, along with some inherited forms.*

*Some existing characters (especially those in Chiukong Gothic) are also modified for improved glyph quality proportions and consistency. And finally a few miscellaneous character additions (even a few outside the common character lists but still within Big5/HKSCS).*

### Glyphs added

| Glyph name         | Character | Note |
| ------------------ | --------- | ---- |
| uni4E93            | 亓 | |
| uni4FEC            | 俬 | |
| uni552D            | 唭 | |
| uni556A            | 啪 | |
| uni55B5            | 喵 | |
| uni55B5.inherited  | 喵 | |
| uni560C            | 嘌 | |
| uni5613            | 嘓 | |
| uni5679            | 噹 | |
| uni56BE            | 嚾 | |
| uni56EA            | 囪 | |
| uni579B            | 垛 | |
| uni57B5            | 垵 | |
| uni57C2            | 埂 | |
| uni5807            | 堇 | |
| uni5871            | 塱 | |
| uni5871\.MN        | 塱 | |
| uni5920            | 夠 | |
| uni598F            | 妏 | |
| uni5998            | 妘 | |
| uni59C5\.MN        | 姅 | |
| uni59F5            | 姵 | |
| uni5A97            | 媗 | |
| uni5C44            | 屄 | |
| uni5ECD            | 廍 | |
| uni5F33            | 弳 | |
| uni6266            | 扦 | |
| uni6427            | 搧 | |
| uni6427\.MN        | 搧 | |
| uni6443            | 摃 | |
| uni6482            | 撂 | |
| uni64C0            | 擀 | |
| uni6506            | 攆 | |
| uni6525            | 攥 | |
| uni66A8            | 暨 | |
| uni67C6            | 柆 | |
| uni67E5            | 查 | |
| uni6A57.MN3        | 橗 | |
| uni6B5C\.MN        | 歜 | |
| uni6B61.MN1        | 歡 | |
| uni6B61.MN2        | 歡 | |
| uni6B61.inherited  | 歡 | |
| uni6C15            | 氕 | |
| uni6C15.inherited2 | 氕 | |
| uni6C18            | 氘 | |
| uni6C1A            | 氚 | |
| uni6C21            | 氡 | |
| uni6C21\.MN        | 氡 | |
| uni6C2A            | 氪 | |
| uni6C30            | 氰 | |
| uni6C30\.MN        | 氰 | |
| uni6C46            | 汆 | |
| uni6C8F            | 沏 | |
| uni6CF5            | 泵 | |
| uni6E9A            | 溚 | |
| uni6E9A.inherited  | 溚 | |
| uni6F72            | 潲 | |
| uni6F72\.MN        | 潲 | |
| uni70F7            | 烷 | |
| uni7113            | 焓 | |
| uni7117            | 焗 | |
| uni7122            | 焢 | |
| uni7122.CL1        | 焢 | |
| uni713F            | 焿 | |
| uni7172            | 煲 | |
| uni7172.inherited  | 煲 | |
| uni717D.MN2        | 煽 | |
| uni7197            | 熗 | |
| uni71B5            | 熵 | |
| uni71B5.CL1        | 熵 | |
| uni72BD            | 犽 | |
| uni7301            | 猁 | |
| uni7374            | 獴 | |
| uni7374\.MN        | 獴 | |
| uni7374.MN3        | 獴 | |
| uni7374.inherited  | 獴 | |
| uni737E            | 獾 | |
| uni737E.inherited  | 獾 | |
| uni743C            | 琼 | Moved from New Simplified repository because it is part of the jf7000 naming character set. The next update of the New Simplified repository will remove this character as a result. |
| uni752D            | 甭 | |
| uni7785            | 瞅 | |
| uni782C            | 砬 | |
| uni784D            | 硍 | |
| uni7850            | 硐 | |
| uni7889\.MN        | 碉 | |
| uni78B4            | 碴 | |
| uni78B4.inherited  | 碴 | |
| uni7921            | 礡 | |
| uni7921.inherited  | 礡 | |
| uni7A4B\.MN        | 穋 | |
| uni7B4A            | 筊 | |
| uni7C84            | 粄 | |
| uni7C91            | 粑 | |
| uni7CA9            | 粩 | |
| uni7CCC            | 糌 | |
| uni7CEC            | 糬 | |
| uni7D6D\.MN        | 絭 | |
| uni7DFE            | 緾 | |
| uni7FA5            | 羥 | |
| uni7FA7            | 羧 | |
| uni7FB0            | 羰 | |
| uni7FF1\.MN        | 翱 | |
| uni808F            | 肏 | |
| uni80BD            | 肽 | |
| uni80C7            | 胇 | |
| uni80DC            | 胜 | |
| uni8148            | 腈 | |
| uni8148\.MN        | 腈 | |
| uni82D9.inherited  | 苙 | |
| uni83C8            | 菈 | |
| uni83C8.inherited  | 菈 | |
| uni8418            | 萘 | |
| uni8418.inherited  | 萘 | |
| uni8423            | 萣 | |
| uni8423.inherited  | 萣 | |
| uni8525.CL1        | 蔥 | |
| uni8525.inherited  | 蔥 | |
| uni853B            | 蔻 | |
| uni853B.inherited  | 蔻 | |
| uni86BA            | 蚺 | |
| uni86BA\.MN        | 蚺 | |
| uni86D0            | 蛐 | |
| uni8893            | 袓 | |
| uni89FC.inherited  | 觼 | This will be the new name for the glyph with the bottom right 攵 component (originally uni89FC). |
| uni8D96            | 趖 | |
| uni8DE9            | 跩 | |
| uni8E29\.MN        | 踩 | |
| uni8E2D            | 踭 | |
| uni8E2D\.MN        | 踭 | |
| uni8E2E            | 踮 | |
| uni8E53            | 蹓 | |
| uni8E5A            | 蹚 | |
| uni8E67            | 蹧 | |
| uni8EA5            | 躥 | |
| uni9109            | 鄉 | |
| uni9150            | 酐 | |
| uni915E            | 酞 | |
| uni916E            | 酮 | |
| uni916F            | 酯 | |
| uni919A            | 醚 | |
| uni919B            | 醛 | |
| uni919B.inherited  | 醛 | |
| uni98EA.inherited  | 飪 | |
| uni9AC2            | 髂 | |
| uni9B5F            | 魟 | |
| uni9B60            | 魠 | |
| uni9B69            | 魩 | |
| uni9B7D            | 魽 | |
| uni9B95            | 鮕 | |
| uni9B98            | 鮘 | |
| uni9BD3            | 鯓 | |

### Glyphs modified

| Glyph name        | Character | Reason                                                                                                                                             |
| ----------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| uni5EC4\.MN       | 廄         | Minor outline fix - Replaced one of the strokes with better quality bezier curves                                                                  |
| uni6A57.inherited | 橗         | Improved proportions of TW/inherited-style 艹 radical                                                                                               |
| uni6BFD           | 毽         | Improved balance of components in Chiukong Gothic glyph (especially in ExtraLight master)                                                          |
| uni6C2F           | 氯         | Changed 气 radical to JP-style                                                                                                                      |
| uni7033.inherited | 瀳         | Improved proportions of TW/inherited-style 艹 radical                                                                                               |
| uni7787           | 瞇         | Improved proportions of the middle 辶 radical                                                                                                       |
| uni7A4B           | 穋         | Changed left 禾 radical to JP-style                                                                                                                 |
| uni7D6D           | 絭         | Slightly improved proportions of some strokes                                                                                                      |
| uni7DB9           | 綹         | Improved balance of the left 糸 radical (especially the last stroke)                                                                                |
| uni81E2           | 臢         | Improved design (again)                                                                                                                            |
| uni8291.inherited | 芑         | Improved proportions of TW/inherited-style 艹 radical                                                                                               |
| uni83E9.inherited | 菩         | Improved proportions of TW/inherited-style 艹 radical                                                                                               |
| uni8500.inherited | 蔀         | Improved proportions of TW/inherited-style 艹 radical                                                                                               |
| uni87D1           | 蟑         | Redo glyph to improve stem thickness consistency and to change CN-style 虫 radical to JP design                                                     |
| uni87D1.CL1       | 蟑         | Redo glyph to improve stem thickness consistency and to change CN-style 虫 radical to JP design                                                     |
| uni89FC           | 觼         | Slightly improved left 角 radical, and bottom right 攵 component is changed to 夂. The glyph that originally had the 攵 form is renamed to uni89FC.inherited. It is under the glyph additions list. |
| uni8DFA           | 跺         | Improved proportions of right 朵 component and changed left 𧾷 component to JP-style                                                                |
| uni8E29           | 踩         | Improved design (again)                                                                                                                            |
| uni8EB2           | 躲         | Improved proportions of right 朵 component                                                                                                          |
| uni8FC7           | 过         | Improved design of top right 寸 component to follow JP-style                                                                                        |
| uni8FD9           | 这         | Improved proportions of 文 component to give more negative space                                                                                    |
| uni8FDB           | 进         | Improved design of 井 component                                                                                                                     |
| uni91A3           | 醣         | Improved design of right 唐 component to match the design of similar components in existing JP glyphs and also changed left 酉 component to JP-style |
| uni923D           | 鈽         | Increased spacing between components                                                                                                               |
| uni92AC           | 銬         | Improved proportions of right 考 component                                                                                                          |
| uni93A6           | 鎦         | Adjusted the design of the right 留 component                                                                                                       |
| uni9464           | 鑤         | Increased spacing between components                                                                                                               |
| uni9476.inherited | 鑶         | Improved proportions of TW/inherited-style 艹 radical                                                                                               |
| uni97F9           | 韹         | Improved proportions (again), changed right 皇 component to JP-style design                                                                         |
| uni97F9.CL1       | 韹         | Improved proportions (again), changed right 皇 component to JP-style design                                                                         |
| uni9937           | 餷         | Adjusted bottom horizontal stroke in 查 component in Heavy                                                                                          |
| uni9937.inherited | 餷         | Adjusted bottom horizontal stroke in 査 component in Heavy                                                                                          |
| uni9937\.MN       | 餷         | Adjusted bottom horizontal stroke in 查 component in Heavy                                                                                          |
| uni9F5C           | 齜         | Improved design of right 此 component to match the design of similar components in existing JP glyphs                                               |
| u20EAC            | 𠺬        | Readjusted the 口 component to match Adobe-designed JP glyphs, and outlines are updated to v2.005.                                                  |
| u270FD.inherited  | 𧃽        | Improved proportions of TW/inherited-style 艹 radical                                                                                               |

### Glyphs renamed

| Glyph name        | Character | Reason |
| ----------------- | --------- | ------ |
| *uni5EC4\.MN* -> **uni5EC4** | 廄 | Source Separation Rule means this glyph is now encoded. |

## 2025-10-28 *(v0.002)*

*This is a quality-of-life update, includes several new characters, which includes the new modern (MN) forms of the 食 radical that follows commercial conventions and the 口 radical covering commonly used Traditional Chinese character sets. The update also standardises the position and design of the 口 component on existing characters to match Adobe-designed JP glyphs. Some miscellaneous fixes and additions are also included.*

### Glyphs added

| Glyph name         | Character |
| ------------------ | --------- |
| uni4F4D            | 位         |
| uni5454            | 呔         |
| uni5463            | 呣         |
| uni5478            | 呸         |
| uni549A\.MN        | 咚         |
| uni54CF            | 哏         |
| uni54D6            | 哖         |
| uni54DE            | 哞         |
| uni54E7            | 哧         |
| uni5511            | 唑         |
| uni5525\.MN        | 唥         |
| uni5530            | 唰         |
| uni5543            | 啃         |
| uni5575            | 啵         |
| uni5576            | 啶         |
| uni5577            | 啷         |
| uni5577\.MN        | 啷         |
| uni55BB            | 喻         |
| uni55D6            | 嗖         |
| uni55F2            | 嗲         |
| uni561C            | 嘜         |
| uni561E            | 嘞         |
| uni5627            | 嘧         |
| uni5665            | 噥         |
| uni5693            | 嚓         |
| uni5CA6            | 岦         |
| uni6460            | 摠         |
| uni7481            | 璁         |
| uni7964\.MN2       | 祤         |
| uni79A4\.MN2       | 禤         |
| uni79AA\.MN2       | 禪         |
| uni7FE9\.MN        | 翩         |
| uni8070            | 聰         |
| uni8525            | 蔥         |
| uni98E0            | 飠         |
| uni98E2\.MN        | 飢         |
| uni98E9\.MN1       | 飩         |
| uni98E9\.MN2       | 飩         |
| uni98EA\.MN        | 飪         |
| uni98EA\.MN3       | 飪         |
| uni98EB\.MN        | 飫         |
| uni98ED\.MN        | 飭         |
| uni98EF\.MN        | 飯         |
| uni98F2\.MN        | 飲         |
| uni98F4\.MN        | 飴         |
| uni98FC\.MN        | 飼         |
| uni98FD\.MN        | 飽         |
| uni98FE\.MN        | 飾         |
| uni9903\.MN        | 餃         |
| uni9905\.MN        | 餅         |
| uni9909\.MN        | 餉         |
| uni990C\.MN        | 餌         |
| uni9911\.MN        | 餑         |
| uni9912\.MN        | 餒         |
| uni9913\.MN        | 餓         |
| uni9918\.MN        | 餘         |
| uni991A\.MN        | 餚         |
| uni991B\.MN        | 餛         |
| uni991E\.MN        | 餞         |
| uni9921\.MN        | 餡         |
| uni9928\.MN        | 館         |
| uni992C\.MN        | 餬         |
| uni9933\.MN        | 餳         |
| uni9935\.MN        | 餵         |
| uni9937            | 餷         |
| uni9937\.MN        | 餷         |
| uni9937\.inherited | 餷         |
| uni9938            | 餸         |
| uni9938\.MN        | 餸         |
| uni993C\.MN        | 餼         |
| uni993D\.MN        | 餽         |
| uni993E\.MN        | 餾         |
| uni993F\.MN        | 餿         |
| uni9943            | 饃         |
| uni9943\.MN        | 饃         |
| uni9943\.MN3       | 饃         |
| uni9943\.inherited | 饃         |
| uni9945\.MN        | 饅         |
| uni9945\.MN3       | 饅         |
| uni9948\.MN        | 饈         |
| uni9949\.MN        | 饉         |
| uni994A\.MN        | 饊         |
| uni994B\.MN        | 饋         |
| uni994C\.MN        | 饌         |
| uni9951\.MN1       | 饑         |
| uni9951\.MN2       | 饑         |
| uni9952\.MN        | 饒         |
| uni9957\.MN        | 饗         |
| uni995C\.MN        | 饜         |
| uni995E\.MN        | 饞         |
| uni9962\.MN        | 饢         |
| uni9A44            | 驄         |

### Glyphs modified

| Glyph name         | Character | Reason                                             |
| ------------------ | --------- | -------------------------------------------------- |
| uni50AF            | 傯         | Improved stroke consistency of inner 夊 component   |
| uni5241            | 剁         | Improved proportions                               |
| uni524E\.inherited | 剎         | Improved proportions                               |
| uni549A            | 咚         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni54B4\.MN        | 咴         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni5525            | 唥         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni552C            | 唬         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni55B3            | 喳         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni55B3\.inherited | 喳         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni55E1            | 嗡         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni55E1\.MN2       | 嗡         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni55EF            | 嗯         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni5600.CL1        | 嘀         | Slight modification of bottom right hook stroke to match glyph in V1 Revival Sans |
| uni562E            | 嘮         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni5657            | 噗         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni5659            | 噙         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni56C6\.inherited | 囆         | Raised 口 radical to match Adobe-designed JP glyphs |
| uni65B0\.CL1       | 新         | Improved proportions of glyph in ExtraLight        |
| uni7E3D            | 總         | Improved stroke consistency of inner 夊 component   |
| uni993F            | 餿         | Fix overlapping stroke bug in ExtraLight           |

### Glyphs renamed
| Glyph name        | Character | Reason |
| ----------------- | --------- | ------ |
| *uni63DE* -> **uni63DE.CL1** | 揞 | Naming consistency; horizontal stroke 音 component (Inherited Glyphs form) should be under CL1 as vertical stroke 音 (same as JP forms) is the default Classic form, but that means this glyph is now unencoded in OTF and TTF fonts. The vertical stroke version is found under V1 Revival Sans. |

### Glyphs removed
| Glyph name        | Character | Reason |
| ----------------- | --------- | ------ |
| uni6062 | 恢 | Unmodified uni6062uE0101-JP glyph at CID 62300 from Source Han Sans v2.005 mistakenly uploaded here. |

## 2025-10-05 *(v0.001)*

*Initial version, spun off from Old Traditional repository.*