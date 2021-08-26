ScriptableX native component corresponding to [ListWidget](https://docs.scriptable.app/listwidget/).

## Props

|Name|Type|Description|Default|
|-|-|-|:-:|
|background|Object|See below 👇||
|background.**color**|[Color](https://docs.scriptable.app/color/)|Background color||
|background.**image**|[Image](https://docs.scriptable.app/image/)|Background image||
|background.**linearGradient**|[LinearGradient](https://docs.scriptable.app/lineargradient/)|Background gradient||
|spacing|Number|Spacing between elements|0|
|url|String|URL to open||
|refreshAfterDate|Date|Earliest date to refresh the widget|`null`|
|padding|Object|See below 👇||
|padding.**top**|Number|Padding on the top side||
|padding.**left**|Number|Padding on the leading side||
|padding.**bottom**|Number|Padding on the bottom side||
|padding.**right**|Number|Padding on the trailing side||
|present|[WIDGET_SIZE](#widget_size)|Size of the preview||

## Enums

### WIDGET_SIZE

|Name|Value|Description|
|-|-|-|
|`WIDGET_SIZE.SMALL`|0|Small preview size|
|`WIDGET_SIZE.MEDIUM`|1|Medium preview size|
|`WIDGET_SIZE.SMALL`|2|Large preview size|