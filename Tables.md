# Tables Component Documentation

## Overview

The AdminDash starter kit provides comprehensive table components for displaying and managing data. These components are built with Tailwind CSS and support dark mode, filtering, pagination, and various interactive features.

## Table of Contents

- [Basic Usage](#basic-usage)
- [Component Structure](#component-structure)
- [Available Components](#available-components)
- [Examples](#examples)
- [Props & Configuration](#props--configuration)
- [Dark Mode Support](#dark-mode-support)
- [Interactive Features](#interactive-features)

## Basic Usage

### Simple Data Table

```blade
<x-data-table>
    <x-slot name="header">
        <h2 class="text-lg font-medium text-gray-800 dark:text-gray-200">Users</h2>
    </x-slot>
    
    <x-slot name="columns">
        <x-table-column sortable="true" field="name">Name</x-table-column>
        <x-table-column sortable="true" field="email">Email</x-table-column>
        <x-table-column field="role">Role</x-table-column>
        <x-table-column field="status">Status</x-table-column>
        <x-table-column field="created_at">Joined</x-table-column>
        <x-table-column>Actions</x-table-column>
    </x-slot>
    
    <x-slot name="rows">
        @foreach($users as $user)
            <x-table-row>
                <x-table-cell>
                    <div class="flex items-center">
                        <img src="{{ $user->avatar }}" class="h-10 w-10 rounded-full" alt="{{ $user->name }}">
                        <div class="ml-4">
                            <div class="text-sm font-medium text-gray-900 dark:text-gray-100">{{ $user->name }}</div>
                            <div class="text-sm text-gray-500 dark:text-gray-400">{{ $user->email }}</div>
                        </div>
                    </div>
                </x-table-cell>
                <x-table-cell>{{ $user->email }}</x-table-cell>
                <x-table-cell>{{ $user->role }}</x-table-cell>
                <x-table-cell>
                    <x-status-badge status="{{ $user->status }}">{{ ucfirst($user->status) }}</x-status-badge>
                </x-table-cell>
                <x-table-cell>{{ $user->created_at->format('M d, Y') }}</x-table-cell>
                <x-table-cell>
                    <x-table-actions :user="$user" />
                </x-table-cell>
            </x-table-row>
        @endforeach
    </x-slot>
</x-data-table>
```

## Component Structure

### Main Table Container

```blade
{{-- resources/views/components/data-table.blade.php --}}
<div class="bg-white dark:bg-gray-800 rounded-lg shadow-sm border border-gray-200 dark:border-gray-700 overflow-hidden mb-6">
    <!-- Table Header -->
    @if(isset($header))
        <div class="p-4 border-b border-gray-200 dark:border-gray-700 bg-gray-50 dark:bg-gray-800/80">
            {{ $header }}
        </div>
    @endif
    
    <!-- Search & Filters -->
    @if($searchable ?? true)
        <x-table-search />
    @endif
    
    @if($filterable ?? true)
        <x-table-filters />
    @endif
    
    <!-- Actions Bar -->
    @if(isset($actions))
        <div class="p-4 border-b border-gray-200 dark:border-gray-700">
            {{ $actions }}
        </div>
    @endif
    
    <!-- Table -->
    <div class="overflow-x-auto">
        <table class="min-w-full divide-y divide-gray-200 dark:divide-gray-700">
            <thead class="bg-gray-50 dark:bg-gray-800/80">
                <tr>
                    @if($selectable ?? false)
                        <th class="px-6 py-3">
                            <input type="checkbox" class="h-4 w-4 text-blue-600 focus:ring-blue-500 border-gray-300 rounded">
                        </th>
                    @endif
                    {{ $columns }}
                </tr>
            </thead>
            <tbody class="bg-white dark:bg-gray-800 divide-y divide-gray-200 dark:divide-gray-700">
                {{ $rows }}
            </tbody>
        </table>
    </div>
    
    <!-- Pagination -->
    @if($paginated ?? true)
        <x-table-pagination :data="$data" />
    @endif
</div>
```

## Available Components

### 1. Table Column Header

```blade
{{-- resources/views/components/table-column.blade.php --}}
@props(['sortable' => false, 'field' => null, 'direction' => null])

<th {{ $attributes->merge(['class' => 'px-6 py-3 text-left text-xs font-medium text-gray-500 dark:text-gray-400 uppercase tracking-wider']) }}>
    @if($sortable)
        <div class="flex items-center cursor-pointer" wire:click="sortBy('{{ $field }}')">
            {{ $slot }}
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 ml-1" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16V4m0 0L3 8m4-4l4 4m6 0v12m0 0l4-4m-4 4l-4-4" />
            </svg>
        </div>
    @else
        {{ $slot }}
    @endif
</th>
```

### 2. Table Row

```blade
{{-- resources/views/components/table-row.blade.php --}}
@props(['selectable' => false])

<tr {{ $attributes->merge(['class' => 'hover:bg-gray-50 dark:hover:bg-gray-700/50']) }}>
    @if($selectable)
        <td class="px-6 py-4 whitespace-nowrap">
            <input type="checkbox" class="h-4 w-4 text-blue-600 focus:ring-blue-500 border-gray-300 rounded">
        </td>
    @endif
    {{ $slot }}
</tr>
```

### 3. Table Cell

```blade
{{-- resources/views/components/table-cell.blade.php --}}
<td {{ $attributes->merge(['class' => 'px-6 py-4 whitespace-nowrap text-sm text-gray-600 dark:text-gray-400']) }}>
    {{ $slot }}
</td>
```

### 4. Status Badge

```blade
{{-- resources/views/components/status-badge.blade.php --}}
@props(['status'])

@php
$classes = match($status) {
    'active' => 'bg-green-100 text-green-800 dark:bg-green-800/30 dark:text-green-400',
    'inactive' => 'bg-red-100 text-red-800 dark:bg-red-800/30 dark:text-red-400',
    'pending' => 'bg-yellow-100 text-yellow-800 dark:bg-yellow-800/30 dark:text-yellow-400',
    default => 'bg-gray-100 text-gray-800 dark:bg-gray-800/30 dark:text-gray-400'
};
@endphp

<span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full {{ $classes }}">
    {{ $slot }}
</span>
```

### 5. Table Actions

```blade
{{-- resources/views/components/table-actions.blade.php --}}
@props(['user'])

<div class="flex justify-end space-x-2">
    <button class="text-blue-600 hover:text-blue-900 dark:text-blue-400 dark:hover:text-blue-300" 
            title="View" onclick="viewUser({{ $user->id }})">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
        </svg>
    </button>
    
    <button class="text-indigo-600 hover:text-indigo-900 dark:text-indigo-400 dark:hover:text-indigo-300" 
            title="Edit" onclick="editUser({{ $user->id }})">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
        </svg>
    </button>
    
    <button class="text-red-600 hover:text-red-900 dark:text-red-400 dark:hover:text-red-300" 
            title="Delete" onclick="deleteUser({{ $user->id }})">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
        </svg>
    </button>
</div>
```

### 6. Table Search

```blade
{{-- resources/views/components/table-search.blade.php --}}
<div class="p-4 border-b border-gray-200 dark:border-gray-700 bg-gray-50 dark:bg-gray-800/80">
    <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
        <h3 class="text-lg font-medium text-gray-800 dark:text-gray-200">{{ $title ?? 'Data Table' }}</h3>
        <div class="relative">
            <input type="text" 
                   placeholder="{{ $placeholder ?? 'Search...' }}"
                   wire:model.live="search"
                   class="w-full md:w-64 pl-10 pr-4 py-2 rounded-lg text-sm bg-white dark:bg-gray-700 border border-gray-300 dark:border-gray-600 focus:outline-none focus:ring-2 focus:ring-blue-500">
            <div class="absolute left-3 top-2.5 text-gray-400">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                </svg>
            </div>
        </div>
    </div>
</div>
```

### 7. Table Filters

```blade
{{-- resources/views/components/table-filters.blade.php --}}
<div class="p-4 border-b border-gray-200 dark:border-gray-700 bg-gray-50 dark:bg-gray-800/50">
    <div class="flex flex-wrap items-center gap-3">
        <!-- Status Filter -->
        <div class="flex items-center">
            <label for="status-filter" class="block text-sm font-medium text-gray-700 dark:text-gray-300 mr-2">Status:</label>
            <select id="status-filter" wire:model.live="statusFilter"
                    class="text-sm rounded-lg border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-700 text-gray-700 dark:text-gray-300 px-3 py-1.5 focus:outline-none focus:ring-2 focus:ring-blue-500">
                <option value="">All</option>
                <option value="active">Active</option>
                <option value="inactive">Inactive</option>
                <option value="pending">Pending</option>
            </select>
        </div>

        <!-- Role Filter -->
        <div class="flex items-center">
            <label for="role-filter" class="block text-sm font-medium text-gray-700 dark:text-gray-300 mr-2">Role:</label>
            <select id="role-filter" wire:model.live="roleFilter"
                    class="text-sm rounded-lg border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-700 text-gray-700 dark:text-gray-300 px-3 py-1.5 focus:outline-none focus:ring-2 focus:ring-blue-500">
                <option value="">All Roles</option>
                <option value="admin">Admin</option>
                <option value="editor">Editor</option>
                <option value="user">User</option>
            </select>
        </div>

        <!-- Clear Filters -->
        <button wire:click="clearFilters" class="text-sm text-blue-600 dark:text-blue-400 hover:underline ml-auto">
            Clear Filters
        </button>
    </div>
</div>
```

### 8. Action Buttons Bar

```blade
{{-- resources/views/components/table-action-bar.blade.php --}}
<div class="p-4 border-b border-gray-200 dark:border-gray-700">
    <div class="flex flex-wrap gap-2">
        <button class="inline-flex items-center px-3 py-1.5 bg-blue-600 hover:bg-blue-700 text-white text-sm font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 mr-1.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6" />
            </svg>
            Add New
        </button>
        
        <button class="inline-flex items-center px-3 py-1.5 bg-gray-200 hover:bg-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-300 text-sm font-medium rounded-md">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 mr-1.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
            </svg>
            Export
        </button>
        
        <button class="inline-flex items-center px-3 py-1.5 bg-red-600 hover:bg-red-700 text-white text-sm font-medium rounded-md">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 mr-1.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
            </svg>
            Delete Selected
        </button>
    </div>
</div>
```

### 9. Table Pagination

```blade
{{-- resources/views/components/table-pagination.blade.php --}}
@props(['data'])

<div class="px-6 py-4 bg-gray-50 dark:bg-gray-800/50 border-t border-gray-200 dark:border-gray-700">
    <div class="flex items-center justify-between">
        <div class="flex items-center">
            <p class="text-sm text-gray-700 dark:text-gray-300">
                Showing
                <span class="font-medium">{{ $data->firstItem() }}</span>
                to
                <span class="font-medium">{{ $data->lastItem() }}</span>
                of
                <span class="font-medium">{{ $data->total() }}</span>
                results
            </p>
        </div>
        
        <div class="flex items-center space-x-2">
            <label for="per-page" class="text-sm text-gray-700 dark:text-gray-300 mr-2">Per Page:</label>
            <select id="per-page" wire:model.live="perPage"
                    class="text-sm rounded-lg border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-700 text-gray-700 dark:text-gray-300 px-3 py-1.5 focus:outline-none focus:ring-2 focus:ring-blue-500">
                <option value="5">5</option>
                <option value="10">10</option>
                <option value="25">25</option>
                <option value="50">50</option>
            </select>
        </div>
        
        {{ $data->links('components.pagination-links') }}
    </div>
</div>
```

## Examples

### User Management Table

```blade
{{-- resources/views/admin/users/index.blade.php --}}
<x-app-layout>
    <div class="p-6">
        <x-data-table :data="$users" searchable filterable selectable>
            <x-slot name="header">
                <div class="flex items-center justify-between">
                    <h2 class="text-lg font-medium text-gray-800 dark:text-gray-200">Users</h2>
                    <x-button onclick="openCreateModal()">Add User</x-button>
                </div>
            </x-slot>
            
            <x-slot name="actions">
                <x-table-action-bar />
            </x-slot>
            
            <x-slot name="columns">
                <x-table-column sortable field="name">User</x-table-column>
                <x-table-column sortable field="role">Role</x-table-column>
                <x-table-column sortable field="status">Status</x-table-column>
                <x-table-column sortable field="created_at">Joined</x-table-column>
                <x-table-column>Actions</x-table-column>
            </x-slot>
            
            <x-slot name="rows">
                @foreach($users as $user)
                    <x-table-row selectable>
                        <x-table-cell>
                            <div class="flex items-center">
                                <img src="{{ $user->avatar_url }}" class="h-10 w-10 rounded-full" alt="{{ $user->name }}">
                                <div class="ml-4">
                                    <div class="text-sm font-medium text-gray-900 dark:text-gray-100">{{ $user->name }}</div>
                                    <div class="text-sm text-gray-500 dark:text-gray-400">{{ $user->email }}</div>
                                </div>
                            </div>
                        </x-table-cell>
                        <x-table-cell>{{ ucfirst($user->role) }}</x-table-cell>
                        <x-table-cell>
                            <x-status-badge :status="$user->status">{{ ucfirst($user->status) }}</x-status-badge>
                        </x-table-cell>
                        <x-table-cell>{{ $user->created_at->format('M d, Y') }}</x-table-cell>
                        <x-table-cell>
                            <x-table-actions :user="$user" />
                        </x-table-cell>
                    </x-table-row>
                @endforeach
            </x-slot>
        </x-data-table>
    </div>
</x-app-layout>
```

### Simple Product Listing

```blade
<x-data-table :data="$products">
    <x-slot name="columns">
        <x-table-column>Image</x-table-column>
        <x-table-column sortable field="name">Product Name</x-table-column>
        <x-table-column sortable field="price">Price</x-table-column>
        <x-table-column sortable field="stock">Stock</x-table-column>
        <x-table-column>Actions</x-table-column>
    </x-slot>
    
    <x-slot name="rows">
        @foreach($products as $product)
            <x-table-row>
                <x-table-cell>
                    <img src="{{ $product->image_url }}" class="h-12 w-12 rounded object-cover" alt="{{ $product->name }}">
                </x-table-cell>
                <x-table-cell class="font-medium">{{ $product->name }}</x-table-cell>
                <x-table-cell>${{ number_format($product->price, 2) }}</x-table-cell>
                <x-table-cell>
                    <span class="px-2 py-1 text-xs rounded-full {{ $product->stock > 0 ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800' }}">
                        {{ $product->stock }}
                    </span>
                </x-table-cell>
                <x-table-cell>
                    <x-table-actions :model="$product" />
                </x-table-cell>
            </x-table-row>
        @endforeach
    </x-slot>
</x-data-table>
```

## Props & Configuration

### Data Table Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `data` | Collection | null | Paginated data collection |
| `searchable` | Boolean | true | Enable search functionality |
| `filterable` | Boolean | true | Enable filter functionality |
| `selectable` | Boolean | false | Enable row selection |
| `paginated` | Boolean | true | Enable pagination |

### Table Column Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `sortable` | Boolean | false | Make column sortable |
| `field` | String | null | Field name for sorting |
| `direction` | String | null | Sort direction (asc/desc) |

### Status Badge Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `status` | String | required | Status value (active, inactive, pending) |

## Dark Mode Support

All table components automatically support dark mode through Tailwind's dark mode classes. The components will adapt their colors based on the user's theme preference.

## Interactive Features

### Sorting
- Click column headers to sort
- Visual indicators show sort direction
- Integrates with Livewire for server-side sorting

### Filtering
- Multiple filter options
- Real-time filtering with Livewire
- Clear all filters functionality

### Search
- Live search as you type
- Searches across specified fields
- Debounced for performance

### Pagination
- Customizable items per page
- Shows result counts
- Navigation controls

### Selection
- Individual row selection
- Select all functionality
- Bulk actions support

## Livewire Integration

The table components are designed to work seamlessly with Livewire for reactive functionality:

```php
<?php

namespace App\Livewire;

use Livewire\Component;
use Livewire\WithPagination;

class UserTable extends Component
{
    use WithPagination;
    
    public $search = '';
    public $statusFilter = '';
    public $roleFilter = '';
    public $sortField = 'name';
    public $sortDirection = 'asc';
    public $perPage = 10;
    
    public function sortBy($field)
    {
        if ($this->sortField === $field) {
            $this->sortDirection = $this->sortDirection === 'asc' ? 'desc' : 'asc';
        } else {
            $this->sortDirection = 'asc';
        }
        
        $this->sortField = $field;
    }
    
    public function clearFilters()
    {
        $this->reset(['search', 'statusFilter', 'roleFilter']);
    }
    
    public function render()
    {
        $users = User::query()
            ->when($this->search, fn($q) => $q->where('name', 'like', '%'.$this->search.'%'))
            ->when($this->statusFilter, fn($q) => $q->where('status', $this->statusFilter))
            ->when($this->roleFilter, fn($q) => $q->where('role', $this->roleFilter))
            ->orderBy($this->sortField, $this->sortDirection)
            ->paginate($this->perPage);
            
        return view('livewire.user-table', compact('users'));
    }
}
```

## Customization

You can easily customize the appearance and behavior of table components by:

1. **Modifying component classes**: Update the Tailwind classes in component files
2. **Adding new props**: Extend components with additional configuration options
3. **Custom slots**: Add new slots for additional content areas
4. **Styling variants**: Create themed versions for different contexts

## Best Practices

1. **Performance**: Use pagination for large datasets
2. **Accessibility**: Include proper ARIA labels and keyboard navigation
3. **Mobile**: Ensure tables are responsive with horizontal scrolling
4. **Loading States**: Show loading indicators during data fetching
5. **Error Handling**: Display appropriate error messages
6. **SEO**: Use semantic HTML elements for better accessibility