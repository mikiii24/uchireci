erDiagram
Ingredient {
int id PK
string name "食材名"
float quantity "数量"
string unit "単位（個, g, mlなど）"
date expires_at "賞味/消費期限"
string memo "メモ"
datetime created_at
datetime updated_at
}


Recipe {
int id PK
string name "レシピ名"
string source "クラシル/AIなど"
string url "参照URL"
datetime created_at
}


RecipeIngredient {
int id PK
int recipe_id FK
string ingredient_name "必要食材名"
float required_quantity "必要量"
string unit "単位"
}


ShoppingItem {
int id PK
string name "購入する食材名"
float quantity "数量"
string unit "単位"
boolean checked "購入済み"
datetime created_at
}


Recipe ||--o{ RecipeIngredient : has