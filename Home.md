import 'package:flutter/material.dart';

enum TabLabelType { text, icon, textWithIcon }
enum TabCount { two, three, four }
enum TabSize { s, m }
enum TopAlignment { left, center, right }

class SwipeableSegmentedControl extends StatefulWidget {
  final TabLabelType type;
  final TabCount count;
  final IconData icon;
  final String text;
  final Color color;
  final Color backgroundColor;
  final TopAlignment alignment;
  final List<Widget>? children;
  final TabSize size;
  final Color selectedColor;
  final Color unselectedColor;
  final TabController? controller;

  const SwipeableSegmentedControl({
    Key? key,
    required this.type,
    required this.count,
    required this.icon,
    required this.text,
    required this.color,
    required this.backgroundColor,
    this.alignment = TopAlignment.center,
    this.children,
    this.size = TabSize.s,
    this.selectedColor = Colors.blue,
    this.unselectedColor = Colors.grey,
    this.controller,
  }) : super(key: key);

  @override
  _SwipeableSegmentedControlState createState() => _SwipeableSegmentedControlState();

  static int _getCountValue(TabCount count) {
    switch (count) {
      case TabCount.two:
        return 2;
      case TabCount.three:
        return 3;
      case TabCount.four:
        return 4;
      default:
        return 2;
    }
  }

  static double _getWidthValue(TabCount count, TabLabelType type, TabSize size) {
    double width;
    switch (type) {
      case TabLabelType.text:
        switch (count) {
          case TabCount.two:
            width = 200.0;
            break;
          case TabCount.three:
            width = 300.0;
            break;
          case TabCount.four:
            width = 400.0;
            break;
          default:
            width = 200.0;
            break;
        }
        break;
      case TabLabelType.icon:
        switch (count) {
          case TabCount.two:
            width = 100.0;
            break;
          case TabCount.three:
            width = 200.0;
            break;
          case TabCount.four:
            width = 300.0;
            break;
          default:
            width = 150.0;
            break;
        }
        break;
      case TabLabelType.textWithIcon:
        switch (count) {
          case TabCount.two:
            width = 250.0;
            break;
          case TabCount.three:
            width = 320.0;
            break;
          case TabCount.four:
            width = 460.0;
            break;
          default:
            width = 250.0;
            break;
        }
        break;
      default:
        width = 200.0;
        break;
    }
    if (size == TabSize.m) {
      width += 50.0; // Add 50 for medium size
    }
    return width;
  }
}

class _SwipeableSegmentedControlState extends State<SwipeableSegmentedControl> with SingleTickerProviderStateMixin {
  late TabController _controller;
  late PageController _pageController;
  double _indicatorPosition = 0.0;
  bool _isDragging = false;

  @override
  void initState() {
    super.initState();
    _controller = widget.controller ?? TabController(length: SwipeableSegmentedControl._getCountValue(widget.count), vsync: this);
    _pageController = PageController(initialPage: _controller.index);
    _controller.addListener(_handleTabSelection);
  }

  @override
  void dispose() {
    _controller.removeListener(_handleTabSelection);
    if (widget.controller == null) {
      _controller.dispose();
    }
    _pageController.dispose();
    super.dispose();
  }

  void _handleTabSelection() {
    if (!_isDragging && _pageController.page != _controller.index.toDouble()) {
      _pageController.animateToPage(
        _controller.index,
        duration: Duration(milliseconds: 300),
        curve: Curves.easeInOut,
      );
    }
    setState(() {
      _indicatorPosition = _controller.index.toDouble();
    });
  }

  void _onPageChanged(int page) {
    if (_controller.index != page) {
      _controller.animateTo(page);
    }
    setState(() {
      _indicatorPosition = page.toDouble();
    });
  }

  void _onHorizontalDragStart(DragStartDetails details) {
    _isDragging = true;
  }

  void _onHorizontalDragUpdate(DragUpdateDetails details) {
    final tabCount = SwipeableSegmentedControl._getCountValue(widget.count);
    final containerWidth = SwipeableSegmentedControl._getWidthValue(widget.count, widget.type, widget.size);
    final tabWidth = containerWidth / tabCount;
    setState(() {
      _indicatorPosition += details.primaryDelta! / tabWidth;
      _indicatorPosition = _indicatorPosition.clamp(0.0, tabCount - 1);
      _pageController.jumpTo(_indicatorPosition * _pageController.viewportFraction * _pageController.position.viewportDimension);
    });
  }

  void _onHorizontalDragEnd(DragEndDetails details) {
    _isDragging = false;
    final int nearestIndex = _indicatorPosition.round();
    _controller.animateTo(nearestIndex);
    _pageController.animateToPage(
      nearestIndex,
      duration: Duration(milliseconds: 300),
      curve: Curves.easeInOut,
    );
    setState(() {
      _indicatorPosition = nearestIndex.toDouble();
    });
  }

  @override
  Widget build(BuildContext context) {
    final int tabCount = SwipeableSegmentedControl._getCountValue(widget.count);
    final double containerWidth = SwipeableSegmentedControl._getWidthValue(widget.count, widget.type, widget.size);
    final double tabWidth = containerWidth / tabCount;

    Alignment alignment;
    switch (widget.alignment) {
      case TopAlignment.left:
        alignment = Alignment.topLeft;
        break;
      case TopAlignment.center:
        alignment = Alignment.topCenter;
        break;
      case TopAlignment.right:
        alignment = Alignment.topRight;
        break;
    }

    return Column(
      children: [
        Align(
          alignment: alignment,
          child: GestureDetector(
            onHorizontalDragStart: _onHorizontalDragStart,
            onHorizontalDragUpdate: _onHorizontalDragUpdate,
            onHorizontalDragEnd: _onHorizontalDragEnd,
            child: Container(
              height: 48,
              width: containerWidth,
              decoration: BoxDecoration(
                border: Border.all(width: 2),
                color: widget.backgroundColor,
                borderRadius: BorderRadius.circular(10),
              ),
              child: Stack(
                children: [
                  AnimatedPositioned(
                    duration: Duration(milliseconds: 300),
                    curve: Curves.easeInOut,
                    left: _indicatorPosition * tabWidth,
                    width: tabWidth,
                    top: 0,
                    bottom: 0,
                    child: Container(
                      decoration: BoxDecoration(
                        borderRadius: BorderRadius.circular(0),
                        color: widget.selectedColor,
                      ),
                    ),
                  ),
                  SizedBox(
                    width: containerWidth,
                    child: TabBar(
                      controller: _controller,
                      indicator: const BoxDecoration(),
                      labelColor: widget.color,
                      unselectedLabelColor: widget.unselectedColor,
                      tabs: List.generate(
                        tabCount,
                            (index) => SegmentTab(
                          label: _buildTabLabel(widget.type, widget.text, widget.icon),
                          color: _controller.index == index ? widget.color : widget.unselectedColor,
                          backgroundColor: Colors.transparent,
                        ),
                      ),
                    ),
                  ),
                ],
              ),
            ),
          ),
        ),
        Expanded(
          child: PageView(
            controller: _pageController,
            onPageChanged: _onPageChanged,
            children: widget.children ??
                List.generate(
                  tabCount,
                      (index) => SampleWidget(
                    label: 'Page ${index + 1}',
                    color: index % 2 == 0 ? Colors.redAccent : Colors.blueAccent,
                    icon: widget.icon,
                  ),
                ),
          ),
        ),
      ],
    );
  }

  Widget _buildTabLabel(TabLabelType type, String text, IconData icon) {
    switch (type) {
      case TabLabelType.text:
        return Text(text);
      case TabLabelType.icon:
        return Icon(icon, size: 24, color: Colors.black);
      case TabLabelType.textWithIcon:
        return Row(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(icon, size: 24, color: Colors.black),
            const SizedBox(width: 8),
            Text(text),
          ],
        );
    }
  }
}

class SegmentTab extends StatelessWidget {
  final Widget label;
  final Color color;
  final Color backgroundColor;

  const SegmentTab({
    Key? key,
    required this.label,
    required this.color,
    required this.backgroundColor,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.symmetric(vertical: 8.0),
      decoration: BoxDecoration(
        color: backgroundColor,
        borderRadius: BorderRadius.circular(0),
      ),
      child: Center(
        child: DefaultTextStyle(
          style: TextStyle(color: color),
          child: label,
        ),
      ),
    );
  }
}

class SampleWidget extends StatelessWidget {
  const SampleWidget({
    Key? key,
    required this.label,
    required this.color,
    required this.icon,
  }) : super(key: key);

  final String label;
  final Color color;
  final IconData icon;

  @override
  Widget build(BuildContext context) {
    return Container(
      color: color,
      alignment: Alignment.center,
      child: Row(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(icon, size: 24, color: Colors.black),
          const SizedBox(width: 8),
          Text(label),
        ],
      ),
    );
  }
}
