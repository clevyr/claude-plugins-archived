# Clevyr Claude Code plugins (archived)

> [!IMPORTANT]
> This repo has been archived. The Clevyr plugin marketplace, including `kubedb`, now lives at [clevyr/claude-plugins](https://github.com/clevyr/claude-plugins), which is private to Clevyr.

If you added this marketplace before the move, your installed plugins keep working: plugin IDs like `kubedb@clevyr` haven't changed. To switch to the current marketplace, run this inside Claude Code:

```
/plugin marketplace remove clevyr
/plugin marketplace add clevyr/claude-plugins
/plugin install kubedb@clevyr
```
