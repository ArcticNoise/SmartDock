---
name: smartdock
description: Use when building or changing a WPF app that uses the SmartDock docking library. Covers dock layouts, adding, closing, floating, and auto-hiding panes, saving and restoring layouts as JSON, MVVM binding of documents and tools, toolbars, themes, and pane events.
---

# SmartDock

SmartDock is a docking library for WPF on .NET 8. A layout is a tree of splits and tab groups. Every pane has a stable `ContentId`, and the dock maps that id back to a control in your app.

Full documentation and API reference: https://arcticnoise.github.io/SmartDock/

## Packages

- `SmartDock` targets `net8.0-windows`. It has the WPF control `DockManager` and pulls in `SmartDock.Core`.
- `SmartDock.Core` targets `net8.0` and does not reference WPF. It has the layout model, the edits in `DockEdit`, and the JSON serializer. Reference it alone when a project only builds or stores layouts.

```bash
dotnet add package SmartDock
```

Both packages use the `SmartDock` namespace.

## Build a layout

Proportions are positive weights. They do not have to sum to 1. A horizontal split lays children out left to right. A vertical split stacks them top to bottom. Content ids are case-sensitive and must be unique.

```csharp
using SmartDock;

var layout = DockTree.Create(DockTree.Split("root", SplitOrientation.Horizontal,
    DockTree.Weighted(0.22, DockTree.Tabs("left", DockKind.Tool,
        DockTree.Tool("solution", "Solution Explorer", canClose: false),
        DockTree.Tool("classes", "Class View"))),
    DockTree.Weighted(0.78, DockTree.Tabs("docs", DockKind.Document,
        DockTree.Document("program", "Program.cs"),
        DockTree.Document("readme", "README.md")))));
```

`DockTree.Document` cannot auto-hide. `DockTree.Tool` can. Object initializers and XAML work on the same types: `DockLayout`, `SplitNode`, `SplitChild`, `TabGroupNode`, and `DockPane`. In XAML the enum values are `Document` and `Horizontal`. In JSON they are `document` and `horizontal`.

`DockTree.Anchor` is an empty tab group. It is a place to restore hidden panes to. The dock does not draw it, and it stays in the tree only while a hidden entry's `GroupId` names it.

```csharp
var layout = DockTree.Create(DockTree.Split("root", SplitOrientation.Horizontal,
    DockTree.Weighted(0.25, DockTree.Anchor("left", DockKind.Tool)),
    DockTree.Weighted(0.75, DockTree.Tabs("docs", DockKind.Document,
        DockTree.Document("program", "Program.cs")))));
layout.Hidden = new List<HiddenEntry>
{
    new() { Pane = DockTree.Tool("solution", "Solution Explorer"), GroupId = "left" }
};
```

`DockEdit.Show(layout, "solution")` puts the tool back in `left` at index 0, and that column keeps its weight of 0.25.

## Edit a layout

`DockEdit` changes the tree and returns `DockEditResult`. A refused edit, such as closing a pane with `CanClose == false` or naming an unknown id, does not throw and does not change the tree. After a successful edit the tree is valid to save.

```csharp
DockEdit.Dock(layout, "readme", "docs", DockSide.Right);          // takes 25% of the anchor
DockEdit.Dock(layout, "classes", "docs", DockSide.Center);        // new selected tab
DockEdit.Reorder(layout, "program", insertionIndex: 1);           // gap in the current list
DockEdit.Move(layout, "program", index: 0);                       // slot in the current group; stays selected
DockEdit.Float(layout, "readme", x: 80, y: 60, width: 480, height: 320);
DockEdit.FloatGroup(layout, "tools", x: 40, y: 50, width: 320, height: 240); // whole group, same id
DockEdit.DockWindow(layout, windowId, "docs", DockSide.Right);   // whole window; Center merges its panes
DockEdit.SetFloatMaximized(layout, "readme", true);              // x, y, width, height stay the restored bounds
DockEdit.DockBack(layout, "readme");
DockEdit.AutoHide(layout, "classes", DockEdit.SuggestEdge(layout, "classes"));
DockEdit.AutoHideFloat(layout, windowId);                        // every pane in that float
DockEdit.AutoHideFloat(layout, windowId, AutoHideEdge.Bottom);
DockEdit.Pin(layout, "classes");
DockEdit.Close(layout, "readme");
DockEdit.Hide(layout, "readme");    // ignores CanClose
DockEdit.Show(layout, "readme");    // selects it in the group it returns to
DockEdit.Remove(layout, "readme");  // ignores CanClose; also drops a hidden pane
DockEdit.CloseFloat(layout, windowId); // closable panes close; the rest return to the main tree
DockEdit.Select(layout, "program");
DockEdit.SetSplitWeights(layout, "root", new[] { 1d, 3d });
```

- `DockSide.Center` needs a tab group as the anchor. Use anchor `""` to drop onto an empty main area.
- `Move` takes the slot the pane will occupy. `Reorder` takes the gap in the current list, so either gap next to the pane does nothing.
- `DockBack` returns a floating pane to its previous group. If that group is gone, it uses the first main-tree group of the same kind, then a new group on the right.
- `Hide` adds the pane to `layout.Hidden` and remembers where it was. `Show` puts it back at the same index in the same tab group. If that group is gone, `Show` tries the same float, then the same auto-hide edge, then the same rule as `DockBack`.
- Hiding a hidden pane, or showing a visible one, succeeds with `Changed` false. An unknown id fails.
- `DockEdit.SetFlyoutSize` sets the flyout size of an auto-hidden pane. A pane auto-hidden by a drop or a float pin gets a flyout size of 240.

`layout.TryLocate(contentId, out PaneLocation location)` reports the group, floating window, or auto-hide edge of a visible pane. `layout.TryGetHidden(contentId, out DockPane pane)` finds a hidden one. `DockPaneStates.Collect` reports `DockPaneState.Hidden` for it. `LayoutMap.Build(layout, knownIds)` lists the visible panes in walk order and fills `MissingContentIds` and `UnplacedContentIds`.

## Save and load JSON

```csharp
string json = DockSerializer.Serialize(layout);          // compact, version 1
byte[] utf8 = DockSerializer.SerializeUtf8(layout);
DockLayout restored = DockSerializer.Deserialize(json);  // throws DockLayoutException on bad input
```

A round trip keeps ids, weights, selection, float bounds, the maximized state, auto-hide flyout sizes, hidden panes, toolbar positions, and an empty group that a hidden entry names. The version must be `1`. Optional fields are left out when they hold the default, so older version 1 files still load. Deserializing does not move any window.

Do not hand-edit a split down to one child, or leave an empty tab group that no hidden entry names. `Serialize` rejects the empty group. Node JSON uses `"type":"split"` and `"type":"tabs"`.

The JSON does not hold the theme, pane icons, or the activation order. Save the theme yourself if the app lets users change it.

## DockManager

Register every content id before you assign `Layout`. A pane with no factory shows a "Missing content" placeholder. The dock creates the element the first time the pane is shown and moves the same element when the pane moves.

```csharp
var dock = new DockManager();
dock.RegisterContent("solution", () => solutionTree);
dock.RegisterContent("program", () => programEditor);
dock.Layout = layout;

dock.FloatPane("program", 120, 80);
dock.SetFloatMaximized("program", true);
if (dock.IsFloatMaximized("program"))
    dock.SetFloatMaximized("program", false);
dock.DockBackPane("program");
dock.DockPaneTo("program", "docs", DockSide.Center);
dock.AutoHidePane("solution");
dock.PinPane("solution");
dock.ClosePane("program");
dock.HidePane("readme");
dock.ShowPane("readme");
dock.ActivatePane("readme");
dock.SetPaneTitle("readme", "README.md*");
dock.SetPaneIcon("readme", icon);
dock.RegisterContent("notes", () => notesEditor);
dock.AddPane(DockTree.Document("notes", "Notes.txt"), "docs", DockSide.Center);
dock.RemovePane("notes");
dock.EditLayout(layout =>
{
    DockEdit.Insert(layout, DockTree.Document("a", "A.txt"), "docs", DockSide.Center);
    DockEdit.Insert(layout, DockTree.Document("b", "B.txt"), "docs", DockSide.Center);
    return DockEditResult.Ok();
});

File.WriteAllText(path, dock.SaveLayout());
dock.LoadLayout(File.ReadAllText(path));
```

Content lifetime:

- `ClosePane`, the tab close button, `RemovePane`, and `HidePane` keep the cached element. Showing the id again returns the same control.
- `ReleaseContent` drops the cached element and detaches it. It returns false when nothing is cached, and while the pane is docked, floating, auto-hidden, or hidden. Remove the pane first.
- The dock never disposes a content element. Your app owns the control.
- To swap a factory, call `dock.Content.Unregister(id)` and then `RegisterContent` again. There is no replace method. If the pane is still open or hidden, the old control stays cached until you call `ReleaseContent` after the pane leaves.

Startup:

- Call `LoadLayout`, assign `Layout`, or set `SavedLayout` before `Window.Show`. The dock has no default layout, and this builds the tree once, so the first frame shows the right layout.
- Floating windows appear once the manager is visible. A float whose bounds miss every current monitor work area is moved onto one.
- To load the file asynchronously, keep the manager `Visibility="Hidden"` until `LoadLayout` returns, then show it.

Other members:

- `EditLayout` runs several `DockEdit` calls on the live layout and rebuilds once. Return `DockEditResult.Ok()` to commit. A failed result or an exception restores the layout from a snapshot.
- `AddPane` inserts one pane and updates the view. Use it or `EditLayout` after inserting panes. Reloading the layout is not needed.
- `SetPaneTitle` and `SetPaneIcon` update every place the pane is shown without rebuilding the tree. A new title raises `LayoutChanged` because titles are saved. Icons are not saved.
- `DockBackPane` docks a floating pane back with the same rule as `DockEdit.DockBack`. A hidden pane fails.
- A caption double-click on a float docks it back when its previous group still exists. Otherwise it maximizes the window.
- When a mouse click closes a float, a floating toolbar, or the auto-hide flyout, the window hides at once and is destroyed right after that click is handled. Docking a toolbar back, or deleting a custom toolbar while it floats, closes its window.
- On a maximized float, a click or a press without movement leaves it maximized. A double-click restores its earlier place and size. Dragging the caption restores that size under the pointer, and the drag continues with the guides.
- `ActiveContentId` is the last selected tab, the content that last received keyboard focus, or the pane that last received a click or focus inside hosted native content.
- `ResizeMode` is `DockResizeMode.Live` by default. `DockResizeMode.Preview` draws a line while dragging a splitter, the flyout edge, or a float edge, and applies the size on release. Escape cancels a drag. `ResizeGripThickness` is the hit size of those edges, 6 DIP at minimum.
- `AnimationsEnabled` is true by default. It fades in the dock guides and slides neighbouring tabs during a tab drag. Set it to false to turn that off.
- `TabPlacement` and `DocumentTabPlacement` are `Top` by default. `Bottom` puts the tab strip under the content of tool groups or document groups.
- A tab strip that is too narrow shows an overflow button. Its menu lists every tab, and picking one selects it.

Native content such as `HwndHost` or `WindowsFormsHost` works in panes, floats, and the auto-hide flyout. An `HwndHost` covers any WPF element drawn on top of it, so do not put an adorner or overlay over hosted native content and expect it to show. A click or focus inside hosted native content, including a child of that window, activates the pane. The message stays with the native window, and focus is not moved. Closing the docking guides repaints a native pane the drop preview covered.

## XAML

```xml
xmlns:dock="clr-namespace:SmartDock;assembly=SmartDock"
xmlns:model="clr-namespace:SmartDock;assembly=SmartDock.Core"
```

The chrome controls can be restyled with an implicit `Style` or a new `Template`:

- `DockTabHeader` is a tab header. `DockCaption` is a caption bar.
- `DockDropPreview` is the landing rectangle shown while dragging.
- `DockGuideButton` is one dock guide button, with `Side`, `IsRootEdge`, and `IsHot`.
- `DockAutoHideButton` is one auto-hide strip button, with `Title`, `Icon`, `Edge`, `IsHovered`, and `IsActive`. `Edge` rotates left by −90° and right by 90°. The default style uses `Dock.Header`, `Dock.Text`, `Dock.Border`, and `Dock.Font`, padding 8,4,8,4, margin 2, and font size 12. `IsHovered` fills `Dock.AccentSoft`. `IsActive` is true while that flyout is open and does not change the default fill. Click and the keyboard open the flyout. Hover does not. Rotation and the hover fill are style triggers, so a style that only sets `Template` keeps them.

Read-only properties for templates are `Title`, `IsSelected`, `IsActive`, `Kind`, `Placement`, `IsHovered`, `ShowClose`, `ShowPin`, `ShowMenu`, and `Icon`. A caption also has `IsAccented`, `IsMaximized`, `ShowMaximize`, and `Role`. `IsActive` is true when that group holds the active pane. The default selected tab and lone caption draw `Dock.Accent` then, and `Dock.AccentInactive` when the pane is selected but the group is not active. `IsAccented` stays the one-pane top bar (panel fill and a 2px edge) and is false on a flyout. The flyout keeps the chrome fill and its edge still follows `IsActive`. A custom style paints from these flags. The default chrome repaints when the active pane changes. Template parts are `PART_Close`, `PART_Pin`, `PART_Menu`, `PART_Maximize`, `PART_Buttons`, `PART_ButtonHost`, `PART_Grip`, `PART_Bar`, `PART_Title`, `PART_Chrome`, and `PART_Face`. A guide button uses `PART_Chrome`, `PART_Plate`, and `PART_Mark`. An auto-hide button uses `PART_Chrome`. Leave a part out and that piece is not shown. The default templates use `DynamicResource` on `Dock.*` keys.

Put these styles in `Application.Resources` or `DockManager.Resources`. Both reach floating windows and the guide overlay. The host window's resources do not. A style added to `DockManager.Resources` after floats exist reaches them the next time `Theme` is assigned, even to the same value.

## Themes

`DockManager.Theme` is a dependency property of type `DockThemeKind`: `Dark` by default, `Light`, or `Blue`. Set or bind it to switch the palette. Open floats and popups repaint.

- A `Dock.*` key in `DockManager.Resources` overrides the theme brush, also after a later `Theme` change. It is copied to floating windows, the guide overlay, the auto-hide flyout, toolbar windows, and the toolbar name dialog. An override added after those windows exist is copied the next time `Theme` is assigned.
- `DockManager.CustomTheme` takes a `DockCustomTheme`, a class you subclass once and reuse in every window. Override `GetResourceUri()` to return the Uri of a resource dictionary. SmartDock reads only the `Dock.*` and `DockMenu.*` keys from it, including keys from dictionaries merged into it, so the dictionary can also hold other styles. A key on `DockManager.Resources` wins, then the custom dictionary, then `Theme`. A key the dictionary does not define stays on `Theme`. The dictionary may set `Dock.AccentInactive`. Dark, light, and blue each define that key. Setting, replacing, or clearing it repaints open floats, the auto-hide flyout, the guide overlay, toolbar windows, and the toolbar name dialog. A Uri that cannot be loaded throws when you set the property. In XAML: `<sd:DockManager.CustomTheme><local:EditorDockTheme/></sd:DockManager.CustomTheme>`.
- The key names are static fields such as `DockTheme.WorkspaceKey`.
- `DockTheme.Apply(element, kind)` and `DockTheme.Apply(dictionary, kind)` write the palette into an element or a dictionary of your own.
- Merge `DockTheme.CreateMenuResources()` and `DockTheme.CreateScrollBarResources()` into the application resources to give the menu bar, context menus, and their scrollbars the dock colors. Scrollbars inside the dock are already themed.
- In XAML, do not use `x:Static` on `DockTheme.Border` or `DockTheme.Panel`. Those names match WPF types and the markup compiler resolves the type instead.

## MVVM

Bind collections instead of calling `AddPane` for every document. `DocumentsSource` and `ToolsSource` take an `IEnumerable` of view models, or of `UIElement`s used as the pane body. With `INotifyCollectionChanged`, Add opens a pane, Remove removes it, Replace swaps it, and Reset reads the list again.

`DocumentItemStyle` and `ToolItemStyle` target `DockItem`. Its `DataContext` is the item, so the setters are plain bindings for `Title`, `ContentId`, `Icon`, `CanClose`, `CanFloat`, `CanAutoHide`, and `HideOnClose`. `Title` and `Icon` update the open tab. `ContentId` is read when the item is added and is the key a saved layout matches. Leave it empty and the dock makes up an id, so a saved layout will not find that pane next time. Give each view model a stable id.

`DocumentTemplate` and `ToolTemplate` are `DataTemplate`s whose content is the view model. `DocumentTemplateSelector` and `ToolTemplateSelector` are tried first. With neither set, the implicit `DataTemplate` for the item type is used, found in the manager, a parent such as the window, or the application resources. One element is built per item and then moved with the pane.

New documents join the document group that last held the active document. New tools join the first tool group.

`ActiveContent` binds two ways. Selecting a bound pane sets it to that item, and setting it activates the pane. It is null when the active pane came from `RegisterContent`.

When the user closes a pane, the dock removes the item from the source if the source is a writable `IList`. `PaneClosing` runs first and can cancel. `HideOnClose` hides the pane and leaves the item. `RemovePane` does not touch the source.

`SavedLayout` is a string property that binds two ways:

- `DockCommands.SaveLayout` writes the current layout into it. The binding updates the view model, and the dock does not reload.
- Any other change to `SavedLayout` loads that text, including a value set before the window is shown. Null or an empty string does nothing. Assigning the same string again does not reload.
- `DockCommands.LoadLayout` reloads the current `SavedLayout`, even when the text has not changed. It cannot execute while `SavedLayout` is null or empty. A non-empty command parameter is loaded instead and then stored in `SavedLayout`.
- Text that cannot be read throws `DockLayoutException` and leaves the current layout in place.

`LoadLayout` restores bound panes by `ContentId`. Bound items the file does not mention open at the default place.

## Toolbars

Put toolbars in `DockManager.ToolBars` or bind `ToolBarsSource`. They dock on the main window or on a pane, including a pane inside a floating window or an open auto-hide flyout. A drop on that flyout docks to it even over a pane or a tray underneath. A pane the flyout does not cover still takes the drop. The flyout's top edge is the first 24 DIP under its caption, as on a docked pane. They do not dock to the outside edges of a floating window. A saved layout from an older version that has a toolbar on a floating window's edge loads that toolbar on the main window's top tray.

```csharp
dock.ToolBars.Add(new ToolBar { Name = "standard" });
DockToolBar.SetTitle(dock.ToolBars[0], "Standard");
```

- Attached properties on a plain `ToolBar`: `DockToolBar.Id`, `Title`, `Edge`, `Band`, `BandIndex`, `Offset`, `Alignment`, `PaneId`, `IsVisible`, `ShowOverflow`, `IsCustomizable`, and `CanFloat`.
- `Edge`, `Band`, `BandIndex`, `Offset`, `Alignment`, and `PaneId` give the default place. They apply until the toolbar has a saved position or the user moves it. Reset on the customize menu restores that place, docks a floating toolbar, and shows a hidden one.
- `PaneId` docks the toolbar on that pane, and it follows the pane when the pane floats or moves. Empty means a window tray.
- `Alignment` is `Start` by default. `End` packs the toolbar against the far end of its band. Dropping a toolbar so its trailing edge lands within 16 device-independent pixels of the far end, or past it, pins it to `End`. Dragging it off that zone packs it from the start. On a band that already has an end-aligned toolbar, the pointer decides instead: a drop over that toolbar, or past it, joins the end-aligned toolbars, and a drop in the gap before it goes after the last start-aligned toolbar, even when the dragged toolbar is longer than the gap. The toolbar moves there while the pointer is still down.
- `IsVisible` false hides the toolbar and keeps its place. `ShowOverflow` is false by default. When the band is too short, a start gap shrinks to nothing before the toolbar overflows, and the stored offset is kept so a wider band puts the toolbar back. The chevron stays inside the tray. Buttons that went into the overflow come back as soon as the band is long enough again.
- For view models, use `ToolBarItemStyle` on `DockToolBarItem` and a `DataTemplate` whose root is a `ToolBar`.
- `DockManager.ToolBarStyle` and `ToolBarStyleSelector` style the toolbars themselves. They apply to every toolbar that has no `Style` of its own: the ones you add to `ToolBars`, the ones built from `ToolBarsSource`, and the custom toolbars SmartDock creates. The selector gets the view model for a source toolbar and the `ToolBar` for the others, and `ToolBarStyle` is used when the selector is not set or returns null. A toolbar that you gave a `Style` keeps it. Changing either property restyles the toolbars that are already open, and setting both to null brings back the implicit `ToolBar` style. Neither is saved in the layout.
- `DockManager.ToolBarPaneTargets` sets which panes take toolbars: `All` (the default), `Documents`, or `Tools`. The main window always takes them. A pane that does not take toolbars draws no band during a drag, and releasing over it leaves the toolbar floating. A toolbar that sits on such a pane, from a loaded layout, a declared `PaneId`, or a change to the property, moves to the main window's top tray. The value is not saved in the layout.
- `CanFloat` false, on `DockToolBar` or `DockToolBarItem`, keeps a toolbar docked. A drag can move it along its tray or to another band of that tray, but not to another tray or into a float. A toolbar that is already floating can still be docked back, by a double-click on the grip or a drag to a tray, and then stays docked. The default is true. It is not saved in the layout.
- While a dragged toolbar is still docked, the drag draws no drop line, no edge guides, and no insertion line. They show once it floats and stay for the rest of that drag, including after it docks again. An open auto-hide flyout stays open while a toolbar is dragged by its grip, including from a pane in a floating window, so the toolbar can dock in the flyout's pane in the same drag. When the drag ends, by a release or by Escape, the flyout closes unless the toolbar is now docked in it. Any other click outside the flyout, including on a toolbar button, closes it as before. Escape cancels the drag and puts a toolbar that started docked back in that tray, even after it tore off. A toolbar that started floating stays floating. A main-window tray the toolbar leaves keeps its size until the release, so the panes stay under the pointer and one drag can dock a docked toolbar on a pane or another tray. Right after it tears off, until the pointer is 48 DIP from the tear-off point, only a tray the pointer is inside can take it back. The zones around trays show nothing there, and a release leaves it floating. Pulling a toolbar off its band shows the floating window on that move, under the pointer, while the button is still down. Dragging a floating toolbar by its caption moves the window with the pointer on each move, the same way a pane float does. Dragging the grip of a floating toolbar that is alone in its window moves the window from the first move, too. A grip press right after a drag is not read as a double-click, so it does not dock the toolbar back.
- Dragging a toolbar over an edge that has no band shows the drop line in the guide overlay, and the edge guides when the pointer is over a pane, and does not open a tray until you drop it there. The caption and the outside edges of a floating pane window show no band, and dropping there leaves the toolbar floating. The right and bottom lines sit inside the window. A point in an empty edge's zone docks on that edge even when it is also in the slop of a tray on another side. A point inside that tray still uses the tray. Escape, or dropping somewhere else, leaves the edge empty. A band that is already there still takes the toolbar while the pointer is down. A new row in a tray waits for the drop as well, because that row would make the tray taller.
- A floating toolbar starts horizontal, including one torn off a left or right edge. Check Vertical on the caption menu or on Add or Remove Buttons to stack the buttons. Drag the right or bottom edge to resize the window. The buttons wrap into a grid, and the window snaps to whole cells so a row stays one height and there is no empty strip. Each button stays the size the toolbar's own template gave it in one line, including an image with no width or height. A style that limits the toolbar's height or width is lifted while the grid is shown, so the extra rows and columns stay whole, and those limits come back when the float is a single row or column again. The smallest size is one button plus the caption and the frame. A grid with at least as many columns as rows is horizontal, including a square. Fewer columns than rows is vertical, even when wide buttons make the window wider than it is tall. The Vertical check follows while the edge is dragged. Moving the edge a few pixels does not flip the wrap. The window takes another wrap only when that wrap is closer to the pointer than the current one by more than half a button. Checking or unchecking Vertical sizes the window to one column or one row, including a window that holds several toolbars, and measures the window again after the orientation change, including a toolbar the host restyles, so the new column or row fits at any display scale. A float that was never resized stays a single row or column. A grid keeps the background, border, and padding the toolbar's template draws around the buttons. A float of more than one line keeps that count when it docks to an edge of the same orientation: rows on a top or bottom tray, columns on a left or right one, pane trays included. Docking to the other orientation gives one line. On a tray too short for the grid, the buttons that do not fit go to the chevron's overflow list. Reset goes back to one line, and `SaveLayout` writes `lines` only when there is more than one. Docked toolbars do not resize by dragging an edge. A vertical float hides the caption grip and makes the caption outside the close button the drag handle, so the float is as wide as its button column or the close button (32/3 DIP, about 10.7, with its glyph at two thirds of the template size) when the column is narrower. A close button from the host's own template gets the same size. A 24 DIP icon column keeps a drag area beside it. A horizontal caption stays at 22 DIP and keeps the template's width and font size. A horizontal float is as wide as its buttons, grip, and chevron, and an empty one is at least two icon slots wide and at least as wide as its caption. A toolbar whose buttons are all hidden counts as empty. The chevron sits at the far end of the row, docked or floating. The grip and the chevron line up with the button band, docked or floating, even when a template margin or tray padding insets the band. Switching an empty custom toolbar to vertical and back measures it again. The overflow chevron shows only when a button does not fit. Combined vertical toolbars share one width, with a separator between them. Escape or a lost capture during that drag keeps the size and orientation from the press. `DockManager.SetToolBarFloatVertical` and `IsToolBarFloatVertical` set and read it. The setter sizes the window to one column or one row, the same way the check does, and does nothing while the toolbar is docked. Docking, docking back, and Reset clear it. `SaveLayout` writes `floatVertical` only when it is true, and writes the snapped width and height with the other float bounds.
- Every part of a floating toolbar is a styleable control: `DockToolBarFloatFrame` (fill, outline, resize strips `PART_RightEdge` and `PART_BottomEdge`; `BorderThickness`, default `1,1,4,4`, is the inset), `DockToolBarCaption` (`PART_Close`, `PART_Grip`, `PART_Title`; `Foreground`, `FontFamily`, `FontSize` style the title), `DockToolBarClose` (the default `PART_Close`; `IsCompact` on a vertical float), `DockToolBarGrip`, `DockToolBarCustomize` (docked too), and `DockToolBarOverflow` (the chevron of a wrapped toolbar; without a style it uses the toolbar template's chevron style). Put an implicit style in `DockManager.Resources` or `Application.Resources`. A host window's resources do not reach toolbar windows.
- A toolbar next to one that wraps to more rows, in a shared floating window or a docked band, now fills the whole band. Before, it stopped at its own height and the strip under it showed the empty window behind. The buttons stay the size they had in one line, at the start of the band.
- Floating toolbars can share one window. Drag a grip onto a float to insert it, drag inside the window to reorder, and drag out to tear one toolbar off. The caption moves the whole window, and dropping it on a tray docks every visible toolbar in order. Close and Alt+F4 hide the whole group and keep the float. A grip double-click or Reset still affects only that toolbar. The caption joins their titles. `MergeFloatingToolBars` and `SplitFloatingToolBar` do the same, and `floatId` and `floatIndex` are omitted when they are the default so an older file stays the same bytes.
- Closing a floating toolbar now hides it. Showing it again brings it back floating where it was. Reset still docks it on its declared place.
- You can make your own toolbars. New Toolbar on the tray menu asks for a name and floats an empty bar near the pointer. Checking or unchecking a toolbar in that menu leaves it open. New Toolbar closes it. `CreateCustomToolBar` does the same and floats it at (48, 48). Alt+drag copies a button onto it and leaves the original in place. The copy clicks the original, and an Image or Path icon shows in both. The copy keeps the original button's width and height. It uses the original style when that style's target type fits, and the toolbar's button style otherwise. A check box uses the toggle style. A plain drag does not move or copy a button. Rename and Delete are on the caption and the grip. Edit Custom Toolbars, after New Toolbar on the tray menu, lists your custom toolbars so you can rename or delete them, and it is disabled when there are none. Add or Remove Buttons on a custom toolbar has Delete Toolbar next to Reset. Both ask before deleting, and deleting a floating toolbar closes its window. `RenameCustomToolBar` and `DeleteCustomToolBar` do the same in code. These dialogs follow the dock theme. Reset clears the copies and leaves the bar where it is. `custom`, `title`, and `items` are omitted when they are the default so an older file stays the same bytes. A custom toolbar's name is the caption and grip tooltip. It is not drawn in the caption, including a vertical float.
- Alt+drag grabs a separator, or any thin item, from anywhere in its slot, not only on the painted line.
- Right-clicking an empty part of a band, the grip, or the chevron opens the toolbar list. A button, or any other item in the toolbar, does not open it. A button with its own `ContextMenu`, or one that opens its own popup on right-click, shows only that. A right-click on an item in the overflow keeps the overflow open and follows the same rule. To do that, SmartDock marks an unhandled right press as handled at the overflow panel, so a handler above the overflow panel needs `handledEventsToo` to see it.

Users drag the grip to move a toolbar, pull it out to float it, and Alt+drag a button to move or hide it. Give every button a stable name or id so its place is saved. `ToolBarItemKeyPath` names the key property. `ToolBarCustomizationEnabled` turns customization off. The dock does not reorder your `Items` or `ItemsSource` unless `ToolBarMoveItemsInSource` is true and both lists are writable. `SaveLayout` writes toolbar positions. A file without toolbars still loads.

## Pane events

`DockManager` raises these besides `LayoutChanged`:

- `PaneClosing` (`DockPaneClosingEventArgs`, a `CancelEventArgs` with `ContentId`) before a pane is removed. Cancel keeps the layout as it was.
- `PaneClosed` (`DockPaneEventArgs`, `ContentId`) after the pane is gone.
- `PaneStateChanged` (`ContentId`, `OldState`, `NewState`) when a pane moves between `DockPaneState.Docked`, `Floating`, `AutoHidden`, and `Hidden`.
- `ActivePaneChanged` (`OldContentId`, `NewContentId`, both nullable) when `ActiveContentId` changes.
- `PaneMounted` (`DockPaneEventArgs`, `ContentId`) after the content element is in a host: the selected tab, a shown float, or an open flyout.
- `PaneUnmounted` (`DockPaneEventArgs`, `ContentId`) after the element is detached.
- `FloatWindowBoundsChanged` (`DockFloatWindowEventArgs`, `Window`, `ContentIds`) once when a floating window has finished moving or resizing.

```csharp
dock.PaneClosing += (_, e) =>
{
    if (e.ContentId == "readme" && unsaved)
        e.Cancel = true;
};
```

- `PaneClosing` covers the tab close button, the flyout close button, `ClosePane`, Ctrl+F4, and closing a float. A float asks once per pane, and any cancel keeps the window and every pane.
- With `HideOnClose`, the same actions raise `PaneClosing` and then hide the pane. `PaneClosed` is not raised.
- Closing the host window closes the floats without raising `PaneClosing`.
- `LoadLayout`, assigning `Layout`, a `SavedLayout` change, `RemovePane`, `HidePane`, `ShowPane`, and `EditLayout` raise `PaneStateChanged` only. They never raise `PaneClosing` or `PaneClosed`.
- `ShowPane` selects the pane but does not focus it. `ActivatePane` shows it if hidden, selects it, opens its flyout or activates its float, and focuses the content.
- `DockPaneState` does not tell you whether the element is in the visual tree. Use `PaneMounted` and `PaneUnmounted` for that. Moving a pane to another host raises `PaneUnmounted` and then `PaneMounted`.
- `FloatWindowBoundsChanged` fires when a caption drag or an edge resize ends and the window's bounds changed. It also fires when SmartDock sets the bounds itself: a loaded layout that shows a float, maximize, and restore. It does not fire on each mouse step, when the drag docks the window, or for a press that doesn't move it. Subscribe to it instead of `LocationChanged` and `SizeChanged` on each float. `LayoutChanged` still does not fire when a float moves.

## Keyboard and commands

Ctrl+Tab opens the pane switcher while Ctrl is held. It lists panes in most-recent order. Tab and Down move down, Shift+Tab and Up move up, releasing Ctrl activates the highlighted pane, and Escape cancels.

```csharp
DockCommands.ClosePane.Execute(null, dock);          // Ctrl+F4; HideOnClose hides instead
DockCommands.NextDocument.Execute(null, dock);       // Ctrl+PageDown
DockCommands.PreviousDocument.Execute(null, dock);   // Ctrl+PageUp
DockCommands.ToggleFloat.Execute(null, dock);        // no default key
DockCommands.ToggleAutoHide.Execute(null, dock);     // no default key
DockCommands.SaveLayout.Execute(null, dock);         // no default key; writes SavedLayout
DockCommands.LoadLayout.Execute(null, dock);         // no default key; reloads SavedLayout
```

The manager and every floating window handle these commands, so they work from XAML with `Command="{x:Static dock:DockCommands.SaveLayout}"`. Replace a command's `InputGestures` to change its key. `DockMru` keeps the activation order outside WPF and is not saved in the layout.
