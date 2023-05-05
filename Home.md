Welcome to the android-flavor-dimensions wiki!

# MEMO

## Default Settings
| Build Variant  | Build Type | Product Flavor | Flavor Dimensions |
| ------------- | ------------- | ------------- | ------------- |
| debug  | debug  | -  | -  |
| release  | release  | -  | -  |

<img width="313" alt="スクリーンショット 2023-05-05 17 20 43" src="https://user-images.githubusercontent.com/18245704/236409778-2692d184-ab15-495f-a579-fd925414318d.png">

## Add Product Flavors
- New Flavors
  - `dev`
  - `prod`

| Build Variant  | Build Type | Product Flavor | Flavor Dimensions |
| ------------- | ------------- | ------------- | ------------- |
| devDebug  | debug  | dev  | -  |
| prodDebug  | debug  | prod  | -  |
| devRelease  | release  | dev  | -  |
| prodRelease  | release  | prod  | -  |

- All flavors must now belong to a named flavor dimension. Learn more at https://d.android.com/r/tools/flavorDimensions-missing-error-message.html
<img width="942" alt="スクリーンショット 2023-05-05 16 52 19" src="https://user-images.githubusercontent.com/18245704/236405088-08299f79-d1c3-41a4-8ca7-9a6efea6aa60.png">

- Solved with `flavorDimensions ""`
aaa

