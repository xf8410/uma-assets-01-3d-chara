# uma-assets-01-3d-chara

赛马娘官方 3D 角色 AssetBundle（分包，仅 Release 存放）。

## 结论在哪

本仓库**只存素材**。逆向结论、格式规格、踩坑记录都在另一个仓库：

- 索引：https://github.com/xf8410/uma-offline/blob/main/ci/README.md
- 机器可读索引：https://raw.githubusercontent.com/xf8410/uma-offline/main/ci/INDEX.json
- AssetBundle 解密：https://github.com/xf8410/uma-offline/blob/main/ci/AB_DECRYPT_SOLVED.md
- 视频/音频判定：https://github.com/xf8410/uma-offline/blob/main/ci/USM_STREAMKEY_VERDICT.md

## 素材怎么用

Release `assets-v1` 下为分卷 tar（part01..partNN），按序解包：

```
for f in uma-assets-01-3d-chara-part*.tar; do tar -xf "$f" -C packs/chara; done
```

分卷内保持原始 bundle 路径与 hash 文件名。