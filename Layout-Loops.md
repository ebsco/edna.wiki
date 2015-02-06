```css
.l2 {
    @list: 1, 2, 3, 4, 5, 6, 7, 8, 9;
    @listLength: length(@list);

    .loop(@arrayLength, @index: 1) when (@index =< @arrayLength) {
        @arrayVal: extract(@list, @index);
        @pcnt: percentage(@arrayVal / 10);

        &-p@{arrayVal} {
			.extra-bits;
            .col:first-child {
                width: @pcnt;
            }
            .col {
                width: percentage((10 - @arrayVal) / 10);
            }
        }
        .loop(@arrayLength, (@index + 1));
    }
    .loop(@listLength);
}
```