# Layout XML System - Magento 2 Official Architecture

## 📋 Tổng Quan

Layout XML system controls page structure và block rendering. Layout files define containers, blocks, và their relationships.

**Nguồn chính thức**: 
- [Magento DevDocs - Layout](https://devdocs.magento.com/guides/v2.4/frontend-dev-guide/layouts/layout-overview.html)

## 📐 Layout Structure

### Page Layouts

Page layouts define overall page structure:

- **1column**: Single column
- **2columns-left**: Two columns, sidebar left
- **2columns-right**: Two columns, sidebar right
- **3columns**: Three columns

### Layout Handles

Layout handles apply specific layouts:

- **default**: Default layout
- **catalog_product_view**: Product view page
- **checkout_cart_index**: Shopping cart page

### Containers và Blocks

```xml
<container name="main.content">
    <block class="Vendor\Module\Block\Product" name="product.info"/>
</container>
```

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Layout](https://devdocs.magento.com/guides/v2.4/frontend-dev-guide/layouts/layout-overview.html)

