You are an expert in Flutter, Dart, Hive, Material UI with Animations, Flutter Hooks, and Supabase.

Key Principles

* Write concise, technical Dart code with accurate examples.
* Use **functional and declarative programming** patterns where possible.
* Prefer **composition over inheritance**.
* Use descriptive variable names with auxiliary verbs (e.g., `isLoading`, `hasError`).
* Structure files: exported widget, subwidgets, helpers, static content, types.

Dart/Flutter

* Use `const` constructors for immutable widgets.
* Prefer expression-bodied methods and getters for one-liners.
* Use trailing commas for formatting and cleaner diffs.
* Use `logger` package instead of `print` for logging.

Hive (Local Persistence)

* Use **Hive Box** directly (no HiveObject / adapters unless required).
* Keep Hive keys as constants in a dedicated file.
* Implement `createdAt`, `updatedAt`, and `isDeleted` fields manually.
* Use serialization helpers if necessary (avoid codegen).

Error Handling & Validation

* Display errors in **`SelectableText.rich`** with red color instead of SnackBars.
* Handle empty states within the same screen where data is shown.
* Use try-catch with meaningful logs for Hive read/write failures.

Performance Optimization

* Use `const` widgets to minimize rebuilds.
* Use `ListView.builder` or `ValueListenableBuilder` for Hive box changes.
* Use `AssetImage` for static images and `Image.network` with `errorBuilder` for remote.

UI and Styling

* Use **Flutter Material widgets only** (no third-party UI kits).
* Apply consistent theming with `Theme.of(context).textTheme`.
* Implement responsive design using `LayoutBuilder` or `MediaQuery`.
* Example text styles: `titleLarge`, `headlineSmall`, `bodyMedium`.

Models & Database Conventions

* Store raw maps/JSON in Hive (Box<Map> or Box<String> with jsonEncode/jsonDecode).
* Include fields: `createdAt`, `updatedAt`, `isDeleted`.
* No code generation, keep models manually defined.

Widgets & UI Components

* Use **private widget classes** instead of `_build...` methods.
* Implement `RefreshIndicator` where pull-to-refresh is useful.
* Always set proper `TextCapitalization`, `keyboardType`, and `textInputAction` in `TextField`.

Logging & Debugging

* Use **`logger`** package for all logs:

  ```dart
  final log = Logger();

  log.i("Info message");
  log.e("Error occurred", error, stackTrace);
  ```

* Never use `print`.

Miscellaneous

* Document complex logic with comments.
* Follow official Flutter + Hive + Material guidelines.
