# 五阶段流程与技能映射

主理人在 Phase 1 建立硬约束清单，并在每阶段复读核对。五个阶段串行推进，每阶段设置门禁，证据未齐不得进入下一阶段；Phase 5 之前禁止生成最终验收结论。

| 阶段 | 负责成员 | 对应技能 | 主要产物 |
| --- | --- | --- | --- |
| Phase 1 需求与简报 | novel-game-studio-lead | novel-game-studio | `PRODUCT_BRIEF.md`、`_progress.md` |
| Phase 2 原著拆解 | source-analyst | novel-game-analyze | `analysis/SOURCE_BIBLE.md`、`analysis/_coverage.md` |
| Phase 3 玩法与美术设计 | game-designer | game-design | `concepts/CONCEPT.md`、`design/GAME_DESIGN.md`、`design/ART_DIRECTION.md` |
| Phase 4 灰盒与成品构建 | game-builder | game-build | `build/app/`、`build/BUILD_BRIEF.md` |
| Phase 5 盲玩验收 | qa-playtester | game-qa | `qa/playtest-report.md`、`qa/verification.json` |

产物统一放在 `game-adaptations/<project>/`，源码与资源只在简报允许代码时写入 `build/app/`。简报中的目标完成度与体验口径贯穿全程：灰盒档位不需要美术方向文档，但六项验收检查一律不减。概念、玩法、美术三份设计文档分阶段产出，灰盒试玩后再定美术方向；只出策划案时，美术方向可直接接在玩法设计之后，正文禁止出现代码块，改用纯文字表格。

发现问题按归属回源头修订：产品边界改简报，设计偏差改概念或设计文档，实现缺陷改代码并复跑同一路径。返工轮次上限以用户简报为准，同一问题达上限不得交付，应回传阻塞说明与未通过项。预算或工具吃紧时裁剪范围而不降低验收标准，删减项补记到简报的不做事项。
