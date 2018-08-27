## Pager
When we want to make a gui partition, we can use this util, see the code below
```
public static void main(String[] args) {
    List<Integer> list = new ArrayList<>();
    for (int i = 1; i <= 20; i++) {
        list.add(i);
    }
    ListPager<Integer> pager = Pagers.newListPager(3, list);
    System.out.println(pager.getPage(-1));
    System.out.println(pager.getPage(0));
    System.out.println(pager.getPage(1));
    System.out.println(pager.getPage(2));
}
```
#### The Output
```
[1, 2, 3]
[1, 2, 3]
[1, 2, 3]
[4, 5, 6]
```

### BTW
More information can be found at [ListPager](https://github.com/602723113/May-Common-Library/blob/dev/common/src/main/java/cc/zoyn/core/util/page/ListPager.java) and [Pagers](https://github.com/602723113/May-Common-Library/blob/dev/common/src/main/java/cc/zoyn/core/util/page/Pagers.java)