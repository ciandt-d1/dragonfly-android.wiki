# Change style

Our label uses the style:

```xml
<style name="Dragonfly.Lens.Label" parent="TextAppearance.AppCompat">
```

You just need to override it.

If you already use Calligraphy, you can change the font too.

Example:

```xml
<style name="Dragonfly.Lens.Label" parent="TextAppearance.AppCompat">
    <item name="fontPath">fonts/Comic-Sans.ttf</item>
    <item name="android:textColor">#ff6600</item>
    <item name="android:textSize">22sp</item>
    <item name="android:textAlignment">center</item>
    <item name="android:padding">8dp</item>
    <item name="android:layout_marginTop">40dp</item>
</style>
```