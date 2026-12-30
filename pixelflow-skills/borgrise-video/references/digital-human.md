# 数字人（CLI 4.1.4 起）

命令可简写为 `borgrise dh ...`。

## 人像资产：让 seedance 认真人质感的脸

真人质感的生成人像（例如 gpt-image-2、image-2.6 出的定妆照）直接传给 seedance，可能会被拒。先注册成虚拟人像资产，再用 `asset://` 引用。

1. **注册**：`digital-human avatar create --name "<资产名，最多 64 字>" --image-url <定妆照 URL> [--description "<简介，最多 300 字>"]`，也可用 `--image-file` 传本地图。
   - 先加 `--dry-run` 核对。
   - 注册不扣额度（2026-12 实测）。
   - 返回里的资产 ID 形如 `asset-2026…`。
   - **CLI 4.1.4 的 `avatar create` 只生成资产 ID，不存进资产库**：`avatar list` 和页面上都看不到。要入库，再调一次 `POST /api/asset/create`，用 CLI 登录的 token：
     - `assetType` 填 `xnszr`，`assetSource` 填 `upload`；
     - `thirdAssetId` 填上一步的资产 ID，`refrenceUrl` 填定妆照 URL；
     - `projectId` 取 `GET /api/projects` 返回的第一个项目；
     - `visibility` 填 0（私有），`categoryId` 填 1，`name`、`description` 和注册时一致。
   - 先把请求体给用户看，再提交。入库后 `avatar list` 和 `avatar refs` 才查得到。
2. **查询**：`digital-human avatar list --type xnszr --page 1 --size 20`。
   - `--type` 可选 `xnszr`（虚拟人像）、`zrszr`（真人数字人）、`ipsc`、`cxsc`。
   - `--source` 可选 `upload`、`authorized`、`buy`。
   - ID 在 `thirdAssetId` 字段。
   - 买来的人像有使用次数（`remainingUseNum`）。
3. **取原图**：`digital-human avatar refs --id <thirdAssetId>` 返回注册时用的原图 URL，可重复传多个 `--id`。
4. **在视频里用**：`video reference --image-url asset://<thirdAssetId>`，和普通参考图一样排在图片1。
   - 图片模型出关键帧时不一定认 `asset://`，改传定妆照或三视图的普通 URL。

注意：

- **只注册生成的虚拟人像**。真人照片（`zrszr`）需要本人活体认证，CLI 不支持；没有肖像授权的真人照片也不能注册成虚拟人像。
- **同一个角色只注册一次**。全片和后续项目都复用同一个 `thirdAssetId`，不要每段重新注册。
- 外星人、卡通角色这类非真人形象，一般不用注册，普通图片 URL 就能用。

## 数字人口播视频

适合单人对镜头口播：主播讲解、带货播报。不适合有走位、多人对话、换场景的剧情镜头，剧情镜头仍用 `video reference`。

- **命令**：`digital-human generate "<播报文案>" --image-url <人像 URL> [--audio-url <音频>] [--voice-type <音色>] [--prompt "<动作描述>"] [--fast] --wait`。
  - 文案和音频至少给一个。给了音频，就按音频对口型，保证和其他段的音色一致。
  - `--fast` 是快速模式；`--mask-url` 指定局部区域。
- **计费**：按次计费（`billType` 1）。价格未测，第一次用时在提交前后各跑一次 `status` 看余额差。
- **历史和清理**：
  - `digital-human history --page 0 --size 20` 查生成记录。
  - `digital-human delete --id <记录 ID>` 删除记录。删除不可恢复，要先问用户。
- 和其他生成命令一样：先 `--dry-run`，只提交一次，超时用 `task status` 查，不重复提交。
