# Instruction block divs and class names

## Generic classes

* class **stgr_block** to mark the outermost div of a instruction blocks
* class **stgr_content** for divs where text can be added

## Sequence

```html
<div class="stgr_block stgr_seq stgr_content">
    <!-- content -->
</div>
```

## Subroutine

```html
<div class="stgr_block stgr_sub">
    <div class="stgr_sub-inner stgr_content">
        <!-- content -->
    </div>
</div>
```

## While

```html
<div class="stgr_block stgr_loop">
    <div class="stgr_condition">
        <!-- content -->
    </div>
    <div class="stgr_loop-body">
        <!-- blocks -->
    </div>
</div>
```

## Repeat

```html
<div class="stgr_block stgr_loop">
    <div class="stgr_loop-body">
        <!-- blocks -->
    </div>
    <div class="stgr_condition stgr_content">
        <!-- content -->
    </div>
</div>
```

## If

```html
<div class="stgr_block stgr_branch">
    <div class="stgr_condition stgr_content">
        <!-- content -->
    </div>
    <div class="stgr_switch-body">
        <div class="stgr_column">
            <!-- blocks -->
        </div>
        <div class="stgr_column">
            <!-- blocks -->
        </div>
    </div>
</div>
```

## Switch

```html
<div class="stgr_block stgr_branch">
    <div class="stgr_condition stgr_content">
        <!-- content -->
    </div>
    <div class="stgr_switch-body">
        <div class="stgr_column">
            <!-- blocks -->
        </div>
        <div class="stgr_column">
            <!-- blocks -->
        </div>
                </div>
        <div class="stgr_column">
            <!-- blocks -->
        </div>
        <!-- ... -->
    </div>
</div>
```

## Empty

<div class="stgr_empty">
    <!-- no content -->
</div>