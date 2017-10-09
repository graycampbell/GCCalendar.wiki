### Documentation

- [Classes](https://graycampbell.github.io/GCCalendar/Classes.html)
  - [GCCalendarView](https://graycampbell.github.io/GCCalendar/Classes/GCCalendarView.html)

- [Enums](https://graycampbell.github.io/GCCalendar/Enums.html)
  - [GCCalendarDisplayMode](https://graycampbell.github.io/GCCalendar/Enums/GCCalendarDisplayMode.html)

- [Protocols](https://graycampbell.github.io/GCCalendar/Protocols.html)
  - [GCCalendarViewDelegate](https://graycampbell.github.io/GCCalendar/Protocols/GCCalendarViewDelegate.html)

### Generating Documentation

```
jazzy -c -a 'Gray Campbell' -u 'https://github.com/graycampbell' -g 'https://github.com/graycampbell/GCCalendar' -m 'GCCalendar' -x -project,GCCalendar.xcodeproj --skip-undocumented --hide-documentation-coverage
```