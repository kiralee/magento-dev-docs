# Theming Architecture - Magento 2 Official Architecture

## 📋 Tổng Quan

Themes control visual appearance của storefront. Themes organize layouts, templates, CSS, và JavaScript files.

**Nguồn chính thức**: 
- [Magento DevDocs - Themes](https://devdocs.magento.com/guides/v2.4/frontend-dev-guide/themes/theme-overview.html)

## 🎨 Theme Structure

### Theme Hierarchy

Themes inherit từ parent themes:

- **Vendor/theme**: Custom theme
- **Magento/luma**: Parent theme
- **Magento/blank**: Base theme

### Theme Components

- **Layouts**: Layout XML files
- **Templates**: PHTML templates
- **CSS/LESS**: Stylesheets
- **JavaScript**: JS files
- **Images**: Image assets

## 📁 Theme Directory

```
app/design/frontend/Vendor/theme/
├── etc/
│   └── view.xml          # Theme configuration
├── web/
│   ├── css/
│   ├── js/
│   └── images/
├── layout/
│   └── default.xml
└── templates/
    └── *.phtml
```

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Themes](https://devdocs.magento.com/guides/v2.4/frontend-dev-guide/themes/theme-overview.html)

