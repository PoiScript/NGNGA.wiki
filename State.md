### `AppState`

全局 state。

```dart
class AppState {
  final UserState userState;
  final SettingsState settings;

  final List<int> pinned;

  final List<UserNotification> notifications;

  final Map<int, User> users;
  final Map<int, PostItem> posts;
  final Map<int, Topic> topics;
  final Map<int, Category> categories;

  final Map<int, CategoryState> categoryStates;
  final Map<int, TopicState> topicStates;
  final CategoryState favoriteState;
  final EditingState editingState;

  final Event<String> topicSnackBarEvt;

  final Client client;
}
```

### `UserState userState`

当前用户的状态。

`UserState` 是一个抽象类，有下列继承：

- `Logged`：已登录的用户。

### `SettingsState settings`

应用的设置。

`SettingsState` 包括使用的域名 `baseUrl`，选用的主题 `theme` 和选用的语言 `locale`。

### `Map<int, User> users`

用户数据，以用户的 uid 作为 key。

### `Map<int, PostItem> posts`

回复数据。

`PostItem` 是一个抽象类，有下列实现：

- `Post`: 普通的回复；

- `TopicPost`: 主贴。API 没有唯一的 id 给主贴，我们选定 `2 ^ 32 - topicId`；

- `Comment`: 评论、贴条。

### `Map<int, Topic> topics`

帖子数据，以帖子的 tid 为 key。

### `Map<int, TopicState> topicStates`

帖子观看状态，以帖子的 tid 为 key。

`TopicState` 包括已经观看的第一个页面和最后一个页面： `firstPage` 和 `lastPage`、帖子的最后一个页面 `maxPage` 以及帖子中回复的 id： `postIds` 。

### `Map<int, Category> categories`

版面数据，以版面的 fid 为 key。

### `Map<int, CategoryState> categoryStates`

版面的观看状态，以版面的 fid 为 key。

`CategoryState` 包括已经观看的最后一个页面：`lastPage`、帖子的最后一个页面 `maxPage` 以及版面中帖子的 id： `topicIds` 。