## DismissibleDialogFragment

* [How to Use](#how-to-use)
* [Example Code](#example-code)
* [Constructors](#constructors)
* [Functions](#functions)

## How to Use
Simply initialize a `DismissibleDialogFragment` with a `AlertDialog` (including a fragment manager / tag if you wish) and to run it, just call `fragment.show()` or `fragment.show(fragmentManager, tag)` if the fragment manager is not set through the constructor.

As this fragment extends [DefaultDialogFragment](https://github.com/pcchin/customdialog/wiki/DefaultDialogFragment), its function can be used within this fragment as well.

To set the buttons for the AlertDialog, do not use the AlertDialog.Builder's `setButton`. Instead, use `setPositiveButton`, `setNegativeButton` and `setNeutralButton` from the fragment.

For this fragment, both [android.app.AlertDialog](https://developer.android.com/reference/android/app/AlertDialog) and [androidx.appcompat.app.AlertDialog](https://developer.android.com/reference/kotlin/androidx/appcompat/app/AlertDialog) can be used.

## Example code
```Java
DismissibleDialogFragment fragment = new DismissibleDialogFragment(
         new AlertDialog.Builder(this)
                .setTitle("Title")
                .setMessage("Message")
                .create());
// Set the buttons here
fragment.setPositiveButton("OK", v -> {
            Toast.makeText(this, "OK pressed", Toast.LENGTH_SHORT).show();
            fragment.dismiss(); // Call this to dismiss the fragment manually
});
fragment.setNegativeButton("Cancel", v -> {
            Toast.makeText(this, "Cancel pressed", Toast.LENGTH_SHORT).show();
            // As fragment.dismiss() is not called, the fragment would not be dismissed when Cancel is pressed
});
fragment.show(getSupportFragmentManager(), "TAG");
```
For overriding the onDialogShown function:
```Java
public static class CustomDismissibleDialogFragment extends DismissibleDialogFragment {
        // Extension of DismissibleDialogFragment with onDialogShown utilized
        public CustomDismissibleDialogFragment() {
            super();
        }

        CustomDismissibleDialogFragment(AlertDialog alertDialog) {
            // Specify the super that you wish to use
            // This would be what you would use to call the fragment
            // e.g. CustomDismissibleDialog dialog = new CustomDismissibleDialog(new AlertDialog.Builder(this).create());
            super(alertDialog);
        }

        @Override
        public void onDialogShown(@NonNull Dialog dialog) {
            Toast.makeText(dialog.getContext(), R.string.toast_on_show, Toast.LENGTH_SHORT).show();
        }
    }
}
```

## Constructors

### public DefaultDialogFragment()
Default constructor, should not be used directly.

### public DefaultDialogFragment(AlertDialog dialog)
One of the possible constructor used. The fragment manager and the tag are assumed to be null, and thus, `fragment.show()` could not be called on this Fragment.

**Parameters**

dialog - The Dialog to be displayed.

### public DefaultDialogFragment(AlertDialog dialog, FragmentManager manager)
One of the possible constructors used. The tag is assumed to be null.

**Parameters**

dialog - The Dialog to be displayed.

manager - The FragmentManager used to display the dialog.

### public DefaultDialogFragment(AlertDialog dialog, FragmentManager manager, String tag)
One of the possible constructors used.

**Parameters**

dialog - The Dialog to be displayed.

manager - The FragmentManager used to display the dialog.

tag - The tag for the Fragment.

## Functions

### public void setPositiveButton(String text, Button.OnClickListener listener)
Sets the positive button of the AlertDialog.

**Parameters**

text - The text for the button.

listener - The OnClickListener for the button.

### public void setNegativeButton(String text, Button.OnClickListener listener)
Sets the negative button of the AlertDialog.

**Parameters**

text - The text for the button.

listener - The OnClickListener for the button.

### public void setNeutralButton(String text, Button.OnClickListener listener)
Sets the neutral button of the AlertDialog.

**Parameters**

text - The text for the button.

listener - The OnClickListener for the button.

### public void onDialogShown(Dialog dialog)
Set the function that would be run on the OnShowListener. This function would run after the buttons are set.

If you wish to run a function within the onShowListener, override this function within a static class that extends this function as shown in the [Example Code](#example-code).

**Parameters**

dialog - The current AlertDialog.