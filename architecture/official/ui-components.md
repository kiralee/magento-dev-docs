# UI Components - Magento 2 Official Architecture

## 📋 Tổng Quan

UI Components là declarative system để build admin interfaces. Components được define trong XML và render bằng JavaScript.

**Nguồn chính thức**: 
- [Magento DevDocs - UI Components](https://devdocs.magento.com/guides/v2.4/ui_comp_guide/bk-ui_comps.html)

## 🧩 Component Types

### Form Components

- **Form**: Main form container
- **Fieldset**: Group of fields
- **Input**: Text input
- **Select**: Dropdown select
- **Multiselect**: Multiple selection
- **Textarea**: Multi-line text
- **WYSIWYG**: Rich text editor

### Listing Components

- **Listing**: Data grid
- **Columns**: Grid columns
- **Filters**: Filtering
- **Paging**: Pagination
- **MassActions**: Bulk actions

### Other Components

- **Modal**: Modal dialogs
- **Tabs**: Tab navigation
- **Buttons**: Action buttons

## 📝 Component Configuration

### XML Configuration

```xml
<form>
    <fieldset name="general">
        <field name="name" formElement="input">
            <settings>
                <label translate="true">Name</label>
            </settings>
        </field>
    </fieldset>
</form>
```

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - UI Components](https://devdocs.magento.com/guides/v2.4/ui_comp_guide/bk-ui_comps.html)

