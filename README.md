# Tally: a sample Penmoss plug-in

A counter kept in your notebook. Add it in Penmoss with **Settings → Plug-Ins → Install from GitHub…**, paste `htxryan/penmoss-sample-plugin`, then turn it on on each device. **New Tally…** is then in a folder's menu.

It is the smallest useful plug-in: a manifest (`penmoss-plugin.json`) and one viewer (`viewer.html`), which reads and writes the item's `tally.json` with `penmoss.call('item.files.read' | 'item.files.write')`. See [Pages and Plug-Ins](https://penmoss.app/docs/plugins/).
