A reusable Vue component for searching and selecting companies with autocomplete functionality.

## Features

- 🔍 **Debounced Search**: Automatically searches companies as you type (300ms delay)
- 🎯 **Smart Filtering**: Uses RSQL queries to filter companies by name
- 🔄 **Return Object**: Returns the full company object, not just the ID
- 📦 **Initial Company Support**: Can display a pre-selected company in the list
- 🎨 **Customizable**: Supports various Vuetify props for styling and validation
- ♿ **Accessible**: Built with Vuetify's accessibility features

## Usage

### Basic Usage

```vue
<template>
  <CompanyAutocomplete v-model="selectedCompany" />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { ICompany } from '@/models'
import CompanyAutocomplete from '@/components/company/CompanyAutocomplete.vue'

const selectedCompany = ref<ICompany | null>(null)
</script>
```

### With Initial Company (Edit Mode)

```vue
<template>
  <CompanyAutocomplete
    v-model="application.company"
    :initial-company="application.company"
    @update:model-value="markAsModified"
  />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { IApplicationDetails } from '@/models'
import CompanyAutocomplete from '@/components/company/CompanyAutocomplete.vue'

const application = ref<IApplicationDetails | null>(null)

const markAsModified = () => {
  // Handle modification
}
</script>
```

### With Validation Rules

```vue
<template>
  <CompanyAutocomplete v-model="selectedCompany" :rules="[rules.required]" clearable />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { ICompany } from '@/models'
import CompanyAutocomplete from '@/components/company/CompanyAutocomplete.vue'

const selectedCompany = ref<ICompany | null>(null)

const rules = {
  required: (value: ICompany | null) => !!value || 'Company is required',
}
</script>
```

### Custom Label and Icon

```vue
<template>
  <CompanyAutocomplete
    v-model="selectedCompany"
    label="Select Organization"
    prepend-inner-icon="mdi-office-building"
    variant="filled"
  />
</template>
```

## Props

| Prop               | Type                                                          | Default        | Description                                                   |
| ------------------ | ------------------------------------------------------------- | -------------- | ------------------------------------------------------------- |
| `modelValue`       | `ICompany \| null`                                            | `null`         | The selected company (v-model)                                |
| `label`            | `String`                                                      | `'Company'`    | Label for the autocomplete field                              |
| `variant`          | `'outlined' \| 'filled' \| 'underlined' \| 'solo' \| 'plain'` | `'outlined'`   | Vuetify variant style                                         |
| `prependInnerIcon` | `String`                                                      | `'mdi-domain'` | Icon displayed inside the field                               |
| `rules`            | `Array<Function>`                                             | `[]`           | Validation rules                                              |
| `clearable`        | `Boolean`                                                     | `false`        | Show clear button                                             |
| `disabled`         | `Boolean`                                                     | `false`        | Disable the field                                             |
| `initialCompany`   | `ICompany \| null`                                            | `null`         | Initial company to include in the list (useful for edit mode) |

## Events

| Event               | Payload            | Description                                   |
| ------------------- | ------------------ | --------------------------------------------- |
| `update:modelValue` | `ICompany \| null` | Emitted when a company is selected or cleared |

## Slots

| Slot      | Description                         |
| --------- | ----------------------------------- |
| `prepend` | Content to prepend before the field |
| `append`  | Content to append after the field   |

## Implementation Details

### API Integration

The component uses the `CompanyService` to fetch companies from the API:

- **Endpoint**: `/api/companies`
- **Query Type**: RSQL (`name=ilike=searchTerm`)
- **Pagination**: Returns top 5 results
- **Debounce**: 300ms delay after user stops typing

### Search Behavior

1. User types in the autocomplete field
2. After 300ms of inactivity, the component sends a search request
3. The search query strips spaces and uses case-insensitive matching
4. Results are displayed in a dropdown
5. When a company is selected, the search input is cleared

### Initial Company Handling

When `initialCompany` prop is provided:

- The initial company is displayed in the list even if it doesn't match the search
- Once the user starts searching, only search results are shown
- This ensures the current selection is always visible in edit mode

## Example: Using in Application Forms

```vue
<template>
  <v-form>
    <v-row>
      <v-col cols="12" md="6">
        <v-text-field v-model="application.title" label="Title" variant="outlined" />
      </v-col>
      <v-col cols="12" md="6">
        <CompanyAutocomplete
          v-model="application.company"
          :initial-company="application.company"
          :rules="[rules.required]"
          @update:model-value="markAsModified"
        />
      </v-col>
    </v-row>
  </v-form>
</template>
```

## Dependencies

- Vue 3
- Vuetify 3
- Company Service (API layer)
- ICompany model

## Notes

- The component requires `CompanyService` to be injected at the app level
- Search queries use RSQL format: `name=ilike=searchterm`
- The component returns the full company object, allowing access to all company properties (id, name, location, etc.)
