# GraphQL Architecture

## 📋 Tổng Quan

GraphQL API của Magento 2 đang được cải thiện với focus vào standardization của object identifiers, type system improvements, và backwards compatibility. Document này phân tích chi tiết về ID Improvement Plan và các architectural decisions liên quan đến GraphQL schema design.

## 🎯 Tại Sao Cần ID Standardization?

### Current State - Vấn Đề

Hiện tại GraphQL schema có inconsistencies trong cách represent object identifiers:
- Một số dùng `Int` type
- Một số dùng `String` type
- Một số dùng `ID` scalar type
- Field names không consistent (`id`, `cart_id`, `identifier`, etc.)

### Desired State - Giải Pháp

Standardization guidelines:
- **Identifier fields và arguments MUST use** `ID` scalar type
- **Identifier fields trong Object Types MUST be** non-nullable (`!`)
- **Identifier fields trong Object Types MUST have** field name `uid`
- **Arguments accept `uid` value MUST have** `uid` trong argument name
- **All objects representing entities MUST have** `uid` field
- **All `ID` values MUST be** unique to their type (no collisions)

## 📐 Terminology

### Primary Identifier

**Primary Identifier**: ID owned bởi current Object Type

**Example**: `Product.id` hoặc `Product.uid`

```graphql
type Product {
  id: Int @deprecated(reason: "Use the 'uid' field instead")
  uid: ID!
  # ... other fields
}
```

### Foreign Identifier

**Foreign Identifier**: ID referencing another Object Type

**Example**: `PaymentMethodInput.code` hoặc `CartItemInput.product_uid`

```graphql
input CartItemInput {
  sku: String! @deprecated(reason: "Use the 'product_uid' field instead")
  product_uid: ID!
  # ... other fields
}
```

## 🔄 Migration Strategy

### Work That Needs To Be Done

#### 1. Object Types và Interfaces với Primary Identifier

**Found**: 51 Objects/Interfaces trong Open-Source schema cần changes.

**Changes Needed**:
- Add new, non-nullable field named `uid` với type `ID`
- Resolve `uid` type to same value như existing primary identifier field
- Deprecate existing primary identifier field với message directing developers to `uid` field

**Example Change**:

```diff
interface ProductInterface {
- id: Int
+ id: Int @deprecated(reason: "Use the 'uid' field instead")
+ uid: ID!
}
```

#### 2. Fields với Foreign Identifier Arguments

**Found**: 10 arguments across 8 fields trong Open-Source schema cần changes.

**Changes Needed**:
- For each argument là foreign identifier:
  - Add new argument với name format `{ForeignObject}_uid`
  - Deprecate existing argument với message directing to new argument
  - Update resolver để use either new hoặc old argument, nhưng throw validation error khi both được use
  - New argument must have same nullability như old argument

**Example Change**:

```diff
type Query {
- cart(cart_id: String!): Cart
+ cart(
+   cart_id: String! @deprecated(reason: "Use the 'cart_uid' argument instead")
+   cart_uid: ID! @doc(description: "ID from the Cart.uid field")
+ ): Cart
}
```

#### 3. Input Object Types với Foreign Identifier Fields

**Found**: 49 fields across 44 Input Object Types trong Open-Source schema cần changes.

**Changes Needed**:
- For each field là foreign identifier:
  - Add new field với name format `{ForeignObject}_uid`
  - Deprecate existing field với message directing to new field
  - Update all related resolvers để use either new hoặc old field, nhưng throw validation error khi both được use
  - New field must have same nullability như old field

**Example Change**:

```diff
input CartItemInput {
- sku: String!
+ sku: String! @deprecated(reason: "Use the 'CartItemInput.product_uid' field instead")
+ product_uid: ID! @doc(description: "ID from the ProductInterface.uid field")
}
```

## 📊 Suggested Grouping of Work

### Grouping Strategy

Ideally, changes được make in groups. Anytime primary identifier field changes trên Object/Interface, same changeset should include changes to all places matching foreign identifier field/argument được use.

**Example**: 
Khi `uid` field được add to `Cart` type trong `Magento/QuoteGraphQl` module, tất cả input objects và arguments reference old `cart_id` should be updated để include new `cart_uid` field.

### Example Breakdown

| Object/Interface | Primary Identifier Field | References |
|------------------|-------------------------|------------|
| Cart | id | Mutation.mergeCarts, Query.cart, AddBundleProductsToCartInput, AddConfigurableProductsToCartInput, ... |
| ProductInterface | id | CartItemInput, ProductSortInput, SendEmailToFriendInput, ... |
| CategoryInterface | id | CategoryTree, ProductFilterInput, CategoryFilterInput, ... |
| CartItemInterface | id | ConfigurableCartItem, DownloadableCartItem, SimpleCartItem, ... |

## ⚠️ Breaking Change Risks

### Must Avoid

Để ensure không break backwards compatibility:

1. **Nullability MUST NOT change**: Existing fields/arguments nullability phải giữ nguyên
2. **Return type MUST NOT change**: Existing fields return type phải giữ nguyên
3. **Fields/arguments MUST NOT be removed**: Existing fields/arguments phải được keep (deprecated)

### Safe Changes

- Adding new fields (non-breaking)
- Deprecating existing fields (non-breaking)
- Adding new arguments (non-breaking nếu optional)

## 📈 Current State Breakdown (Open-Source)

### Primary Identifier Fields

| Primary Identifier Field Name | Count |
|-------------------------------|-------|
| id | 34 |
| option_id | 10 |
| option_type_id | 4 |
| order_number | 1 |
| value_id | 1 |
| agreement_id | 1 |

**Total**: 51 Object Types và Interfaces

### Foreign Identifier Arguments

| Foreign Identifier Argument Name | Count |
|--------------------------------|-------|
| id | 4 |
| cart_id | 1 |
| identifier | 1 |
| identifiers | 1 |
| source_cart_id | 1 |
| destination_cart_id | 1 |
| orderNumber | 1 |

**Total**: 10 arguments across 8 different fields

### Foreign Identifier Input Fields

| Foreign Identifier Field Name | Count |
|-------------------------------|-------|
| cart_id | 26 |
| sku | 3 |
| attribute_code | 2 |
| cart_item_id | 2 |
| code | 2 |
| customer_address_id | 2 |
| carrier_code | 1 |
| category_id | 1 |
| link_id | 1 |
| method_code | 1 |
| parent_sku | 1 |
| product_id | 1 |
| region_code | 1 |
| variant_sku | 1 |

**Total**: 49 fields across 44 different Input Objects

## 🔧 Implementation Details

### Resolver Updates

Resolvers cần được update để support both old và new identifiers:

```php
public function resolve($field, $args, $context, $info)
{
    // Support both old and new identifier
    $cartId = $args['cart_uid'] ?? $args['cart_id'] ?? null;
    
    if (isset($args['cart_uid']) && isset($args['cart_id'])) {
        throw new GraphQlInputException(
            __('Cannot use both cart_uid and cart_id arguments')
        );
    }
    
    if (!$cartId) {
        throw new GraphQlInputException(
            __('Either cart_uid or cart_id must be provided')
        );
    }
    
    // Convert old ID format to new format if needed
    if (isset($args['cart_id'])) {
        $cartId = $this->convertToUid($cartId);
    }
    
    return $this->cartRepository->get($cartId);
}
```

### Validation

GraphQL schema validation cần ensure:
- Both old và new arguments không được use cùng lúc
- At least one identifier được provide
- Type compatibility được maintain

## 🎯 Benefits

### 1. Consistency

- Consistent identifier representation across schema
- Easier to understand và use API

### 2. Type Safety

- `ID` scalar type provides better type safety
- Non-nullable fields ensure data integrity

### 3. Future-Proof

- Standardized approach cho future extensions
- Easier to maintain và extend

### 4. Developer Experience

- Clear deprecation messages guide developers
- Consistent naming conventions

## 📚 Best Practices

### 1. Always Use UID for New Code

Khi develop new GraphQL types hoặc fields:
- Always use `uid: ID!` cho identifiers
- Never introduce new `id: Int` fields

### 2. Migration Path

Khi migrate existing code:
- Add `uid` field
- Deprecate old `id` field
- Update resolvers để support both
- Document migration timeline

### 3. Documentation

- Document deprecation timeline
- Provide migration examples
- Update API documentation

## 🔗 References

- [GraphQL ID Improvement Plan](https://github.com/magento/architecture/blob/main/design-documents/graph-ql/id-improvement-plan.md)
- [GraphQL Best Practices](./graphql-architecture.md#best-practices)
- [Service Isolation Architecture](./service-isolation.md)

---

**Next**: [Frontend Architecture](./frontend-architecture.md)

