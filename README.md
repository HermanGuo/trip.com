# SQL Debug Lab

可交互的 MySQL 慢查询排查学习页：按「现象 → EXPLAIN → 根因 → 优化 → 验证」闭环练习，适合后端面试口述训练。

## 打开方式

```bash
# 方式一：直接用浏览器打开
open sql-debug-lab/index.html

# 方式二：本地静态服务
python3 -m http.server 8765 --directory sql-debug-lab
# 然后访问 http://localhost:8765
```

## 学什么

1. **排查路径** — 偶发慢 vs 必现慢，七步心智模型  
2. **EXPLAIN 解码台** — 点击 type / key / rows / Extra 看风险与改法  
3. **索引失效诊所** — 函数运算、隐式转换、左模糊、最左前缀、低区分度  
4. **案例推演** — 深度分页完整闭环  
5. **优化手册** — 索引 / SQL / 业务 / 配置 / 锁  
6. **面试追问** — ALL 是否一定不行、为何不走索引、filesort、offset  
7. **1 分钟口述稿** — 可复制背诵  

单文件、无构建依赖，离线也可打开（需联网加载字体）。
