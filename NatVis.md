[Create custom views of C++ objects in the debugger using the Natvis framework](https://learn.microsoft.com/en-us/visualstudio/debugger/create-custom-views-of-native-objects?view=vs-2022)

❗️Always define a ***Parse*** field that matches any of the patterns.

❗️Use the same pattern on the DisplayString.

Table of supported types with their default patterns:

| Type | Pattern |
|-|-|
| Point | `Pnt: ({x},{y})` |
| Line | `Seg: {initialPoint} - {finalPoint}` |
| Arc | `Arc: C: {centerPoint} R: {radius} AngIni: {initialAngle} AngPaso: {sweepAngle}` |
| List | `List` |


# Point

```cpp
class DemoPoint
{
public:
    double demoX;
    double demoY;
};
```

```xml
<Type Name="DemoPoint">
    <DisplayString>Pnt: ({demoX},{demoY})</DisplayString>
    <Expand>
        <Synthetic Name="Parse">
            <DisplayString>Pnt: ({demoX},{demoX})</DisplayString>
        </Synthetic>
    </Expand>
</Type>
```

# Line Segment

```cpp
class DemoLineSegment
{
public:
    DemoPoint demoInitialPoint;
    DemoPoint demoFinalPoint;
};
```

```xml
<Type Name="DemoLineSegment">
    <DisplayString>Seg: {demoInitialPoint} - {demoFinalPoint}</DisplayString>
    <Expand>
        <Synthetic Name="Parse">
            <DisplayString>Seg: {demoInitialPoint} - {demoFinalPoint}</DisplayString>
        </Synthetic>
    </Expand>
</Type>
```

# Arc Segment

```cpp
class DemoArcSegment
{
public:
    DemoPoint demoCenterPoint;
    double demoInitialAngle;
    double demoSweepAngle;
    double demoRadius;
};
```

```xml
<Type Name="DemoArcSegment">
    <DisplayString>Arc: C: {demoCenterPoint} R: {demoRadius} AngIni: {demoInitialAngle} AngPaso: {demoSweepAngle}</DisplayString>
    <Expand>
        <Synthetic Name="Parse">
            <DisplayString> Arc: C: {demoCenterPoint} R: {demoRadius} AngIni: {demoInitialAngle} AngPaso: {demoSweepAngle} </DisplayString>
        </Synthetic>
    </Expand>
</Type>
```


# Segment (with unions)

```cpp
class DemoSegment
{
public:
    enum SegmentType { Line, Arc };
    union Segment {
        DemoLineSegment line;
        DemoArcSegment arc;
    };
    SegmentType type;
    Segment segment;
};
```

```xml
<Type Name="DemoSegment">
    <DisplayString Condition="type == 0">{segment.line}</DisplayString>
    <DisplayString Condition="type == 1">{segment.arc}</DisplayString>
    <Expand>
        <Synthetic Name="Parse">
            <DisplayString Condition="type == 0">{segment.line}</DisplayString>
            <DisplayString Condition="type == 1">{segment.arc}</DisplayString>
        </Synthetic>
    </Expand>
</Type>
```


# Rectangle

```cpp
class DemoRectangle
{
public:
    float bottomLeftX;
    float bottomLeftY;
    float width;
    float height;
};
```

```xml
<Type Name="DemoRectangle">
    <DisplayString>List</DisplayString>
    <Expand>
        <Synthetic Name="[0]">
            <DisplayString>Seg: ({bottomLeftX},{bottomLeftY}) - ({bottomLeftX + width},{bottomLeftY})</DisplayString>
        </Synthetic>
        <Synthetic Name="[1]">
            <DisplayString>Seg: ({bottomLeftX + width},{bottomLeftY}) - ({bottomLeftX + width},{bottomLeftY + height})</DisplayString>
        </Synthetic>
        <Synthetic Name="[2]">
            <DisplayString>Seg: ({bottomLeftX + width},{bottomLeftY + height}) - ({bottomLeftX},{bottomLeftY + height})</DisplayString>
        </Synthetic>
        <Synthetic Name="[3]">
            <DisplayString>Seg: ({bottomLeftX},{bottomLeftY + height}) - ({bottomLeftX},{bottomLeftY})</DisplayString>
        </Synthetic>
    </Expand>
</Type>
```

# List of itself

```cpp
class DemoListOfItself
{
public:
    struct DemoListOfItself* Next, * Previous;

    float x;
    float y;
};
```

```xml
<Type Name="DemoListOfItself">
    <DisplayString ExcludeView="item">List of Points</DisplayString>
    <DisplayString IncludeView="item">Pnt: ({x},{y})</DisplayString>
    <Expand>
        <LinkedListItems ExcludeView="item">
            <HeadPointer>this</HeadPointer>
            <NextPointer>Next</NextPointer>
            <ValueNode>*this,view(item)</ValueNode>
        </LinkedListItems>
    </Expand>
</Type>
```