## DefaultDialogFragment

* [How to Use](#How_to_Use)
* Example Code
* Constructors
* Functions

## How to Use
Simply initialize a `DefaultDialogFragment` with a `Dialog` (including a fragment manager / tag if you wish) and to run it, just call `fragment.show()` or `fragment.show(fragmentManager, tag)` if the fragment manager is not set through the constructor.

Do note that `getTag()` is unable to get the actual tag for the Fragment as it is final and unable to be overridden. Thus, use `getFragmentTag()` to get the actual tag for the Fragment.

## Example code
```Java
// If the FragmentManager is set in the constructor
DefaultDialogFragment fragment = new DefaultDialogFragment(
                new AlertDialog.Builder(this)
                        .setTitle(R.string.button_1)
                        .setMessage(R.string.button_1_text)
                        .create(),
                getSupportFragmentManager(), "TAG");
fragment.show();

// If the FragmentManager is not set in the constructor
DefaultDialogFragment fragment = new DefaultDialogFragment(
                new AlertDialog.Builder(this)
                        .setTitle(R.string.button_1)
                        .setMessage(R.string.button_1_text)
                        .create());
fragment.show(getSupportFragmentManager(), "TAG");

// For getting and setting whether the fragment is rotatable, defaults to true
boolean rotatable = fragment.isRotatable();
fragment.setRotatable(false);

// For getting and setting the tag for the fragment separately
String tag = fragment.getFragmentTag();
fragment.setFragmentTag("TAG");
```

## Constructors

### public DefaultDialogFragment()
Default constructor, should not be used directly.

### public DefaultDialogFragment(Dialog dialog)
One of the possible constructor used. The fragment manager and the tag are assumed to be null, and thus, `fragment.show()` could not be called on this Fragment.

**Parameters**

dialog - The Dialog to be displayed.

### public DefaultDialogFragment(Dialog dialog, FragmentManager manager)
One of the possible constructors used. The tag is assumed to be null.

**Parameters**

dialog - The Dialog to be displayed.
manager - The FragmentManager used to display the dialog.

### public DefaultDialogFragment(Dialog dialog, FragmentManager manager, String tag)
One of the possible constructors used.

**Parameters**

dialog - The Dialog to be displayed.
manager - The FragmentManager used to display the dialog.
tag - The tag for the Fragment.

## Functions