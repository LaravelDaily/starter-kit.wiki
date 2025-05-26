<html><head></head><body><h1>Buttons Component Documentation</h1>
<h2>Overview</h2>
<p>The AdminDash starter kit provides a comprehensive set of button components with various styles, sizes, states, and interactive features. All buttons support dark mode and include accessibility features.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#basic-usage">Basic Usage</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-variants">Button Variants</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-sizes">Button Sizes</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-states">Button States</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#icon-buttons">Icon Buttons</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-groups">Button Groups</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#social-buttons">Social Buttons</a<html><head></head><body><h1>Buttons Component Documentation</h1>
<h2>Overview</h2>
<p>The AdminDash starter kit provides a comprehensive set of button components with various styles, sizes, states, and interactive features. All buttons support dark mode and include accessibility features.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#basic-usage">Basic Usage</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-variants">Button Variants</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-sizes">Button Sizes</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-states">Button States</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#icon-buttons">Icon Buttons</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-groups">Button Groups</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#social-buttons">Social Buttons</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#props--configuration">Props &amp; Configuration</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#examples">Examples</a></li>
</ul>
<h2>Basic Usage</h2>
<h3>Simple Button</h3>
<pre><code class="language-blade">&lt;x-button&gt;Click Me&lt;/x-button&gt;
</code></pre>
<h3>Button with Variant</h3>
<pre><code class="language-blade">&lt;x-button variant="primary"&gt;Primary Button&lt;/x-button&gt;
&lt;x-button variant="secondary"&gt;Secondary Button&lt;/x-button&gt;
&lt;x-button variant="success"&gt;Success Button&lt;/x-button&gt;
</code></pre>
<h2>Button Variants</h2>
<h3>1. Primary Buttons</h3>
<pre><code class="language-blade">{{-- resources/views/components/button.blade.php --}}
@props([
    'variant' =&gt; 'primary',
    'size' =&gt; 'default',
    'disabled' =&gt; false,
    'loading' =&gt; false,
    'type' =&gt; 'button'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors disabled:opacity-50 disabled:cursor-not-allowed';

$variantClasses = [
    'primary' =&gt; 'bg-blue-600 hover:bg-blue-700 text-white focus:ring-blue-500',
    'secondary' =&gt; 'bg-gray-200 hover:bg-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-300 focus:ring-gray-500',
    'success' =&gt; 'bg-green-600 hover:bg-green-700 text-white focus:ring-green-500',
    'danger' =&gt; 'bg-red-600 hover:bg-red-700 text-white focus:ring-red-500',
    'warning' =&gt; 'bg-yellow-500 hover:bg-yellow-600 text-white focus:ring-yellow-500',
    'info' =&gt; 'bg-indigo-600 hover:bg-indigo-700 text-white focus:ring-indigo-500',
];

$sizeClasses = [
    'xs' =&gt; 'px-2.5 py-1.5 text-xs',
    'sm' =&gt; 'px-3 py-1.5 text-sm',
    'default' =&gt; 'px-4 py-2 text-base',
    'lg' =&gt; 'px-5 py-2.5 text-lg',
    'xl' =&gt; 'px-6 py-3 text-xl',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
@endphp

&lt;button 
    {{ $attributes-&gt;merge(['type' =&gt; $type, 'class' =&gt; $classes]) }}
    @if($disabled) disabled @endif
&gt;
    @if($loading)
        &lt;svg class="animate-spin -ml-1 mr-2 h-4 w-4 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"&gt;
            &lt;circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"&gt;&lt;/circle&gt;
            &lt;path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"&gt;&lt;/path&gt;
        &lt;/svg&gt;
    @endif
    {{ $slot }}
&lt;/button&gt;
</code></pre>
<h3>2. Outline Buttons</h3>
<pre><code class="language-blade">{{-- resources/views/components/button-outline.blade.php --}}
@props([
    'variant' =&gt; 'primary',
    'size' =&gt; 'default',
    'disabled' =&gt; false,
    'type' =&gt; 'button'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors border disabled:opacity-50 disabled:cursor-not-allowed';

$variantClasses = [
    'primary' =&gt; 'border-blue-600 text-blue-600 hover:bg-blue-50 dark:hover:bg-blue-900/20 dark:text-blue-400 dark:border-blue-400 focus:ring-blue-500',
    'secondary' =&gt; 'border-gray-600 text-gray-600 hover:bg-gray-50 dark:hover:bg-gray-700/50 dark:text-gray-400 dark:border-gray-400 focus:ring-gray-500',
    'success' =&gt; 'border-green-600 text-green-600 hover:bg-green-50 dark:hover:bg-green-900/20 dark:text-green-400 dark:border-green-400 focus:ring-green-500',
    'danger' =&gt; 'border-red-600 text-red-600 hover:bg-red-50 dark:hover:bg-red-900/20 dark:text-red-400 dark:border-red-400 focus:ring-red-500',
    'warning' =&gt; 'border-yellow-500 text-yellow-500 hover:bg-yellow-50 dark:hover:bg-yellow-900/20 dark:text-yellow-400 dark:border-yellow-400 focus:ring-yellow-500',
    'info' =&gt; 'border-indigo-600 text-indigo-600 hover:bg-indigo-50 dark:hover:bg-indigo-900/20 dark:text-indigo-400 dark:border-indigo-400 focus:ring-indigo-500',
];

$sizeClasses = [
    'xs' =&gt; 'px-2.5 py-1.5 text-xs',
    'sm' =&gt; 'px-3 py-1.5 text-sm',
    'default' =&gt; 'px-4 py-2 text-base',
    'lg' =&gt; 'px-5 py-2.5 text-lg',
    'xl' =&gt; 'px-6 py-3 text-xl',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
@endphp

&lt;button 
    {{ $attributes-&gt;merge(['type' =&gt; $type, 'class' =&gt; $classes]) }}
    @if($disabled) disabled @endif
&gt;
    {{ $slot }}
&lt;/button&gt;
</code></pre>
<h2>Button Sizes</h2>
<pre><code class="language-blade">&lt;!-- Extra Small --&gt;
&lt;x-button size="xs"&gt;Extra Small&lt;/x-button&gt;

&lt;!-- Small --&gt;
&lt;x-button size="sm"&gt;Small&lt;/x-button&gt;

&lt;!-- Default --&gt;
&lt;x-button&gt;Default&lt;/x-button&gt;

&lt;!-- Large --&gt;
&lt;x-button size="lg"&gt;Large&lt;/x-button&gt;

&lt;!-- Extra Large --&gt;
&lt;x-button size="xl"&gt;Extra Large&lt;/x-button&gt;
</code></pre>
<h2>Button States</h2>
<h3>3. Loading Button</h3>
<pre><code class="language-blade">{{-- resources/views/components/button-loading.blade.php --}}
@props([
    'loading' =&gt; false,
    'loadingText' =&gt; 'Loading...',
    'variant' =&gt; 'primary'
])

&lt;x-button :variant="$variant" :loading="$loading" {{ $attributes }}&gt;
    @if($loading)
        {{ $loadingText }}
    @else
        {{ $slot }}
    @endif
&lt;/x-button&gt;
</code></pre>
<h3>Usage Example:</h3>
<pre><code class="language-blade">&lt;x-button-loading 
    :loading="$isSubmitting" 
    loading-text="Saving..." 
    wire:click="save"
    variant="primary"
&gt;
    Save Changes
&lt;/x-button-loading&gt;
</code></pre>
<h2>Icon Buttons</h2>
<h3>4. Icon Button Component</h3>
<pre><code class="language-blade">{{-- resources/views/components/icon-button.blade.php --}}
@props([
    'icon' =&gt; null,
    'iconPosition' =&gt; 'left',
    'variant' =&gt; 'primary',
    'size' =&gt; 'default',
    'rounded' =&gt; false
])

@php
$roundedClass = $rounded ? 'rounded-full p-2' : 'rounded-md';
$baseClasses = "inline-flex items-center justify-center font-medium focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors $roundedClass";

$variantClasses = [
    'primary' =&gt; 'bg-blue-600 hover:bg-blue-700 text-white focus:ring-blue-500',
    'secondary' =&gt; 'bg-gray-200 hover:bg-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-300 focus:ring-gray-500',
    'success' =&gt; 'bg-green-600 hover:bg-green-700 text-white focus:ring-green-500',
    'danger' =&gt; 'bg-red-600 hover:bg-red-700 text-white focus:ring-red-500',
];

$sizeClasses = [
    'sm' =&gt; $rounded ? 'p-1.5' : 'px-2.5 py-1.5 text-sm',
    'default' =&gt; $rounded ? 'p-2' : 'px-4 py-2',
    'lg' =&gt; $rounded ? 'p-3' : 'px-5 py-2.5 text-lg',
];

$iconSizeClasses = [
    'sm' =&gt; 'h-4 w-4',
    'default' =&gt; 'h-5 w-5',
    'lg' =&gt; 'h-6 w-6',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
$iconSize = $iconSizeClasses[$size];
@endphp

&lt;button {{ $attributes-&gt;merge(['class' =&gt; $classes]) }}&gt;
    @if($icon &amp;&amp; $iconPosition === 'left')
        @include("icons.{$icon}", ['class' =&gt; $iconSize . ($slot-&gt;isEmpty() ? '' : ' mr-2')])
    @endif
    
    {{ $slot }}
    
    @if($icon &amp;&amp; $iconPosition === 'right')
        @include("icons.{$icon}", ['class' =&gt; $iconSize . ($slot-&gt;isEmpty() ? '' : ' ml-2')])
    @endif
&lt;/button&gt;
</code></pre>
<h3>Icon Button Examples:</h3>
<pre><code class="language-blade">&lt;!-- Icon only buttons --&gt;
&lt;x-icon-button icon="plus" variant="primary" rounded /&gt;
&lt;x-icon-button icon="x" variant="secondary" rounded /&gt;
&lt;x-icon-button icon="check" variant="success" rounded /&gt;
&lt;x-icon-button icon="trash" variant="danger" rounded /&gt;

&lt;!-- Buttons with icons and text --&gt;
&lt;x-icon-button icon="plus" variant="primary"&gt;Add Item&lt;/x-icon-button&gt;
&lt;x-icon-button icon="save" variant="success"&gt;Save&lt;/x-icon-button&gt;
&lt;x-icon-button icon="trash" variant="danger" icon-position="right"&gt;Delete&lt;/x-icon-button&gt;
</code></pre>
<h2>Button Groups</h2>
<h3>5. Button Group Component</h3>
<pre><code class="language-blade">{{-- resources/views/components/button-group.blade.php --}}
@props(['vertical' =&gt; false])

@php
$classes = $vertical 
    ? 'inline-flex flex-col rounded-md shadow-sm' 
    : 'inline-flex rounded-md shadow-sm';
@endphp

&lt;div {{ $attributes-&gt;merge(['class' =&gt; $classes, 'role' =&gt; 'group']) }}&gt;
    {{ $slot }}
&lt;/div&gt;
</code></pre>
<h3>6. Button Group Item</h3>
<pre><code class="language-blade">{{-- resources/views/components/button-group-item.blade.php --}}
@props([
    'first' =&gt; false,
    'last' =&gt; false,
    'active' =&gt; false,
    'variant' =&gt; 'secondary'
])

@php
$baseClasses = 'relative inline-flex items-center px-4 py-2 text-sm font-medium focus:z-10 focus:outline-none focus:ring-2 focus:ring-blue-500';

$positionClasses = match(true) {
    $first =&gt; 'rounded-l-lg border',
    $last =&gt; 'rounded-r-lg border-t border-r border-b',
    default =&gt; 'border-t border-b border-r'
};

$variantClasses = $active 
    ? 'bg-blue-100 text-blue-700 dark:bg-blue-900/30 dark:text-blue-400 border-blue-500'
    : 'bg-white dark:bg-gray-700 text-gray-700 dark:text-gray-300 border-gray-200 dark:border-gray-600 hover:bg-gray-50 dark:hover:bg-gray-600';

$classes = $baseClasses . ' ' . $positionClasses . ' ' . $variantClasses;
@endphp

&lt;button {{ $attributes-&gt;merge(['class' =&gt; $classes]) }}&gt;
    {{ $slot }}
&lt;/button&gt;
</code></pre>
<h3>Button Group Examples:</h3>
<pre><code class="language-blade">&lt;!-- Horizontal Button Group --&gt;
&lt;x-button-group&gt;
    &lt;x-button-group-item first active&gt;Day&lt;/x-button-group-item&gt;
    &lt;x-button-group-item&gt;Week&lt;/x-button-group-item&gt;
    &lt;x-button-group-item last&gt;Month&lt;/x-button-group-item&gt;
&lt;/x-button-group&gt;

&lt;!-- Icon Button Group --&gt;
&lt;x-button-group&gt;
    &lt;x-button-group-item first&gt;
        &lt;x-icon name="list" class="h-5 w-5" /&gt;
    &lt;/x-button-group-item&gt;
    &lt;x-button-group-item&gt;
        &lt;x-icon name="grid" class="h-5 w-5" /&gt;
    &lt;/x-button-group-item&gt;
    &lt;x-button-group-item last&gt;
        &lt;x-icon name="table" class="h-5 w-5" /&gt;
    &lt;/x-button-group-item&gt;
&lt;/x-button-group&gt;
</code></pre>
<h2>Social Buttons</h2>
<h3>7. Social Button Component</h3>
<pre><code class="language-blade">{{-- resources/views/components/social-button.blade.php --}}
@props([
    'provider' =&gt; 'google',
    'size' =&gt; 'default'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors';

$providerClasses = [
    'facebook' =&gt; 'bg-[#1877F2] hover:bg-[#166FE5] text-white focus:ring-[#1877F2]',
    'twitter' =&gt; 'bg-[#1DA1F2] hover:bg-[#1A91DA] text-white focus:ring-[#1DA1F2]',
    'google' =&gt; 'bg-[#EA4335] hover:bg-[#D73925] text-white focus:ring-[#EA4335]',
    'github' =&gt; 'bg-[#333333] hover:bg-[#2B2B2B] text-white focus:ring-[#333333]',
];

$sizeClasses = [
    'sm' =&gt; 'px-3 py-1.5 text-sm',
    'default' =&gt; 'px-4 py-2',
    'lg' =&gt; 'px-6 py-3 text-lg',
];

$classes = $baseClasses . ' ' . $providerClasses[$provider] . ' ' . $sizeClasses[$size];
@endphp

&lt;button {{ $attributes-&gt;merge(['class' =&gt; $classes]) }}&gt;
    @include("icons.{$provider}", ['class' =&gt; 'w-5 h-5 mr-2'])
    {{ $slot ?: ucfirst($provider) }}
&lt;/button&gt;
</code></pre>
<h3>Social Button Examples:</h3>
<pre><code class="language-blade">&lt;x-social-button provider="facebook"&gt;Sign in with Facebook&lt;/x-social-button&gt;
&lt;x-social-button provider="google"&gt;Sign in with Google&lt;/x-social-button&gt;
&lt;x-social-button provider="github"&gt;Sign in with GitHub&lt;/x-social-button&gt;
&lt;x-social-button provider="twitter"&gt;Sign in with Twitter&lt;/x-social-button&gt;
</code></pre>
<h2>Props &amp; Configuration</h2>
<h3>Button Component Props</h3>

Prop | Type | Default | Description
-- | -- | -- | --
variant | String | 'primary' | Button style (primary, secondary, success, danger, warning, info)
size | String | 'default' | Button size (xs, sm, default, lg, xl)
disabled | Boolean | false | Disable the button
loading | Boolean | false | Show loading state
type | String | 'button' | HTML button type


<h2>Examples</h2>
<h3>Form Buttons</h3>
<pre><code class="language-blade">{{-- resources/views/components/form-buttons.blade.php --}}
&lt;div class="flex justify-end space-x-3"&gt;
    &lt;x-button variant="secondary" type="button" onclick="window.history.back()"&gt;
        Cancel
    &lt;/x-button&gt;
    
    &lt;x-button variant="secondary" type="button"&gt;
        Save as Draft
    &lt;/x-button&gt;
    
    &lt;x-button-loading 
        :loading="$isSubmitting" 
        loading-text="Creating..." 
        type="submit"
        variant="primary"
    &gt;
        Create Product
    &lt;/x-button-loading&gt;
&lt;/div&gt;
</code></pre>
<h3>Action Buttons</h3>
<pre><code class="language-blade">{{-- Table row actions --}}
&lt;div class="flex justify-end space-x-2"&gt;
    &lt;x-icon-button 
        icon="eye" 
        variant="primary" 
        rounded 
        size="sm"
        onclick="viewRecord({{ $record-&gt;id }})"
        title="View"
    /&gt;
    
    &lt;x-icon-button 
        icon="edit" 
        variant="secondary" 
        rounded 
        size="sm"
        onclick="editRecord({{ $record-&gt;id }})"
        title="Edit"
    /&gt;
    
    &lt;x-icon-button 
        icon="trash" 
        variant="danger" 
        rounded 
        size="sm"
        onclick="deleteRecord({{ $record-&gt;id }})"
        title="Delete"
    /&gt;
&lt;/div&gt;
</code></pre>
<h3>Modal Buttons</h3>
<pre><code class="language-blade">{{-- Modal footer buttons --}}
&lt;div class="bg-gray-50 dark:bg-gray-700 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse"&gt;
    &lt;x-button 
        variant="primary" 
        class="w-full sm:ml-3 sm:w-auto"
        onclick="confirmAction()"
    &gt;
        Confirm
    &lt;/x-button&gt;
    
    &lt;x-button 
        variant="secondary" 
        class="mt-3 w-full sm:mt-0 sm:w-auto"
        onclick="closeModal()"
    &gt;
        Cancel
    &lt;/x-button&gt;
&lt;/div&gt;
</code></pre>
<h3>Loading States</h3>
<pre><code class="language-blade">{{-- Different loading button examples --}}
&lt;div class="space-y-4"&gt;
    &lt;x-button-loading 
        :loading="$saving" 
        loading-text="Saving..."
        wire:click="save"
    &gt;
        Save Changes
    &lt;/x-button-loading&gt;
    
    &lt;x-button-loading 
        :loading="$deleting" 
        loading-text="Deleting..."
        variant="danger"
        wire:click="delete"
    &gt;
        Delete Item
    &lt;/x-button-loading&gt;
    
    &lt;x-button-loading 
        :loading="$submitting" 
        loading-text="Processing..."
        variant="success"
        size="lg"
        wire:click="submit"
    &gt;
        Submit Form
    &lt;/x-button-loading&gt;
&lt;/div&gt;
</code></pre>
<h2>Accessibility Features</h2>
<p>All button components include:</p>
<ul>
<li>Proper focus management with visible focus rings</li>
<li>Keyboard navigation support</li>
<li>ARIA attributes where appropriate</li>
<li>Disabled state handling</li>
<li>Screen reader friendly text</li>
</ul>
<h2>Dark Mode Support</h2>
<p>All button components automatically adapt to dark mode using Tailwind's dark mode classes, ensuring consistent appearance across themes.</p>
<h2>Best Practices</h2>
<ol>
<li><strong>Use semantic button types</strong> - Set appropriate <code>type</code> attribute for form buttons</li>
<li><strong>Provide loading states</strong> - Show feedback during async operations</li>
<li><strong>Use consistent variants</strong> - Stick to your design system's color scheme</li>
<li><strong>Add tooltips for icon-only buttons</strong> - Ensure accessibility</li>
<li><strong>Group related actions</strong> - Use button groups for related functionality</li>
<li><strong>Test keyboard navigation</strong> - Ensure all buttons are keyboard accessible</li>
</ol>
<h2>Integration with Livewire</h2>
<pre><code class="language-blade">{{-- Livewire component example --}}
&lt;div&gt;
    &lt;x-button-loading 
        :loading="$processing" 
        loading-text="Processing..."
        wire:click="processData"
        variant="primary"
    &gt;
        Process Data
    &lt;/x-button-loading&gt;
    
    &lt;x-button 
        variant="secondary"
        wire:click="$refresh"
    &gt;
        Refresh
    &lt;/x-button&gt;
    
    &lt;x-button 
        variant="danger"
        wire:click="clearData"
        wire:confirm="Are you sure you want to clear all data?"
    &gt;
        Clear Data
    &lt;/x-button&gt;
&lt;/div&gt;
</code></pre></body></html># Buttons Component Documentation

## Overview

The AdminDash starter kit provides a comprehensive set of button components with various styles, sizes, states, and interactive features. All buttons support dark mode and include accessibility features.

## Table of Contents

- [[Basic Usage](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#basic-usage)](#basic-usage)
- [[Button Variants](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-variants)](#button-variants)
- [[Button Sizes](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-sizes)](#button-sizes)
- [[Button States](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-states)](#button-states)
- [[Icon Buttons](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#icon-buttons)](#icon-buttons)
- [[Button Groups](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-groups)](#button-groups)
- [[Social Buttons](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#social-buttons)](#social-buttons)
- [[Props & Configuration](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#props--configuration)](#props--configuration)
- [[Examples](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#examples)](#examples)

## Basic Usage

### Simple Button

```blade
<x-button>Click Me</x-button>
```

### Button with Variant

```blade
<x-button variant="primary">Primary Button</x-button>
<x-button variant="secondary">Secondary Button</x-button>
<x-button variant="success">Success Button</x-button>
```

## Button Variants

### 1. Primary Buttons

```blade
{{-- resources/views/components/button.blade.php --}}
@props([
    'variant' => 'primary',
    'size' => 'default',
    'disabled' => false,
    'loading' => false,
    'type' => 'button'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors disabled:opacity-50 disabled:cursor-not-allowed';

$variantClasses = [
    'primary' => 'bg-blue-600 hover:bg-blue-700 text-white focus:ring-blue-500',
    'secondary' => 'bg-gray-200 hover:bg-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-300 focus:ring-gray-500',
    'success' => 'bg-green-600 hover:bg-green-700 text-white focus:ring-green-500',
    'danger' => 'bg-red-600 hover:bg-red-700 text-white focus:ring-red-500',
    'warning' => 'bg-yellow-500 hover:bg-yellow-600 text-white focus:ring-yellow-500',
    'info' => 'bg-indigo-600 hover:bg-indigo-700 text-white focus:ring-indigo-500',
];

$sizeClasses = [
    'xs' => 'px-2.5 py-1.5 text-xs',
    'sm' => 'px-3 py-1.5 text-sm',
    'default' => 'px-4 py-2 text-base',
    'lg' => 'px-5 py-2.5 text-lg',
    'xl' => 'px-6 py-3 text-xl',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
@endphp

<button 
    {{ $attributes->merge(['type' => $type, 'class' => $classes]) }}
    @if($disabled) disabled @endif
>
    @if($loading)
        <svg class="animate-spin -ml-1 mr-2 h-4 w-4 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
        </svg>
    @endif
    {{ $slot }}
</button>
```

### 2. Outline Buttons

```blade
{{-- resources/views/components/button-outline.blade.php --}}
@props([
    'variant' => 'primary',
    'size' => 'default',
    'disabled' => false,
    'type' => 'button'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors border disabled:opacity-50 disabled:cursor-not-allowed';

$variantClasses = [
    'primary' => 'border-blue-600 text-blue-600 hover:bg-blue-50 dark:hover:bg-blue-900/20 dark:text-blue-400 dark:border-blue-400 focus:ring-blue-500',
    'secondary' => 'border-gray-600 text-gray-600 hover:bg-gray-50 dark:hover:bg-gray-700/50 dark:text-gray-400 dark:border-gray-400 focus:ring-gray-500',
    'success' => 'border-green-600 text-green-600 hover:bg-green-50 dark:hover:bg-green-900/20 dark:text-green-400 dark:border-green-400 focus:ring-green-500',
    'danger' => 'border-red-600 text-red-600 hover:bg-red-50 dark:hover:bg-red-900/20 dark:text-red-400 dark:border-red-400 focus:ring-red-500',
    'warning' => 'border-yellow-500 text-yellow-500 hover:bg-yellow-50 dark:hover:bg-yellow-900/20 dark:text-yellow-400 dark:border-yellow-400 focus:ring-yellow-500',
    'info' => 'border-indigo-600 text-indigo-600 hover:bg-indigo-50 dark:hover:bg-indigo-900/20 dark:text-indigo-400 dark:border-indigo-400 focus:ring-indigo-500',
];

$sizeClasses = [
    'xs' => 'px-2.5 py-1.5 text-xs',
    'sm' => 'px-3 py-1.5 text-sm',
    'default' => 'px-4 py-2 text-base',
    'lg' => 'px-5 py-2.5 text-lg',
    'xl' => 'px-6 py-3 text-xl',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
@endphp

<button 
    {{ $attributes->merge(['type' => $type, 'class' => $classes]) }}
    @if($disabled) disabled @endif
>
    {{ $slot }}
</button>
```

## Button Sizes

```blade
<!-- Extra Small -->
<x-button size="xs">Extra Small</x-button>

<!-- Small -->
<x-button size="sm">Small</x-button>

<!-- Default -->
<x-button>Default</x-button>

<!-- Large -->
<x-button size="lg">Large</x-button>

<!-- Extra Large -->
<x-button size="xl">Extra Large</x-button>
```

## Button States

### 3. Loading Button

```blade
{{-- resources/views/components/button-loading.blade.php --}}
@props([
    'loading' => false,
    'loadingText' => 'Loading...',
    'variant' => 'primary'
])

<x-button :variant="$variant" :loading="$loading" {{ $attributes }}>
    @if($loading)
        {{ $loadingText }}
    @else
        {{ $slot }}
    @endif
</x-button>
```

### Usage Example:
```blade
<x-button-loading 
    :loading="$isSubmitting" 
    loading-text="Saving..." 
    wire:click="save"
    variant="primary"
>
    Save Changes
</x-button-loading>
```

## Icon Buttons

### 4. Icon Button Component

```blade
{{-- resources/views/components/icon-button.blade.php --}}
@props([
    'icon' => null,
    'iconPosition' => 'left',
    'variant' => 'primary',
    'size' => 'default',
    'rounded' => false
])

@php
$roundedClass = $rounded ? 'rounded-full p-2' : 'rounded-md';
$baseClasses = "inline-flex items-center justify-center font-medium focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors $roundedClass";

$variantClasses = [
    'primary' => 'bg-blue-600 hover:bg-blue-700 text-white focus:ring-blue-500',
    'secondary' => 'bg-gray-200 hover:bg-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-300 focus:ring-gray-500',
    'success' => 'bg-green-600 hover:bg-green-700 text-white focus:ring-green-500',
    'danger' => 'bg-red-600 hover:bg-red-700 text-white focus:ring-red-500',
];

$sizeClasses = [
    'sm' => $rounded ? 'p-1.5' : 'px-2.5 py-1.5 text-sm',
    'default' => $rounded ? 'p-2' : 'px-4 py-2',
    'lg' => $rounded ? 'p-3' : 'px-5 py-2.5 text-lg',
];

$iconSizeClasses = [
    'sm' => 'h-4 w-4',
    'default' => 'h-5 w-5',
    'lg' => 'h-6 w-6',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
$iconSize = $iconSizeClasses[$size];
@endphp

<button {{ $attributes->merge(['class' => $classes]) }}>
    @if($icon && $iconPosition === 'left')
        @include("icons.{$icon}", ['class' => $iconSize . ($slot->isEmpty() ? '' : ' mr-2')])
    @endif
    
    {{ $slot }}
    
    @if($icon && $iconPosition === 'right')
        @include("icons.{$icon}", ['class' => $iconSize . ($slot->isEmpty() ? '' : ' ml-2')])
    @endif
</button>
```

### Icon Button Examples:

```blade
<!-- Icon only buttons -->
<x-icon-button icon="plus" variant="primary" rounded />
<x-icon-button icon="x" variant="secondary" rounded />
<x-icon-button icon="check" variant="success" rounded />
<x-icon-button icon="trash" variant="danger" rounded />

<!-- Buttons with icons and text -->
<x-icon-button icon="plus" variant="primary">Add Item</x-icon-button>
<x-icon-button icon="save" variant="success">Save</x-icon-button>
<x-icon-button icon="trash" variant="danger" icon-position="right">Delete</x-icon-button>
```

## Button Groups

### 5. Button Group Component

```blade
{{-- resources/views/components/button-group.blade.php --}}
@props(['vertical' => false])

@php
$classes = $vertical 
    ? 'inline-flex flex-col rounded-md shadow-sm' 
    : 'inline-flex rounded-md shadow-sm';
@endphp

<div {{ $attributes->merge(['class' => $classes, 'role' => 'group']) }}>
    {{ $slot }}
</div>
```

### 6. Button Group Item

```blade
{{-- resources/views/components/button-group-item.blade.php --}}
@props([
    'first' => false,
    'last' => false,
    'active' => false,
    'variant' => 'secondary'
])

@php
$baseClasses = 'relative inline-flex items-center px-4 py-2 text-sm font-medium focus:z-10 focus:outline-none focus:ring-2 focus:ring-blue-500';

$positionClasses = match(true) {
    $first => 'rounded-l-lg border',
    $last => 'rounded-r-lg border-t border-r border-b',
    default => 'border-t border-b border-r'
};

$variantClasses = $active 
    ? 'bg-blue-100 text-blue-700 dark:bg-blue-900/30 dark:text-blue-400 border-blue-500'
    : 'bg-white dark:bg-gray-700 text-gray-700 dark:text-gray-300 border-gray-200 dark:border-gray-600 hover:bg-gray-50 dark:hover:bg-gray-600';

$classes = $baseClasses . ' ' . $positionClasses . ' ' . $variantClasses;
@endphp

<button {{ $attributes->merge(['class' => $classes]) }}>
    {{ $slot }}
</button>
```

### Button Group Examples:

```blade
<!-- Horizontal Button Group -->
<x-button-group>
    <x-button-group-item first active>Day</x-button-group-item>
    <x-button-group-item>Week</x-button-group-item>
    <x-button-group-item last>Month</x-button-group-item>
</x-button-group>

<!-- Icon Button Group -->
<x-button-group>
    <x-button-group-item first>
        <x-icon name="list" class="h-5 w-5" />
    </x-button-group-item>
    <x-button-group-item>
        <x-icon name="grid" class="h-5 w-5" />
    </x-button-group-item>
    <x-button-group-item last>
        <x-icon name="table" class="h-5 w-5" />
    </x-button-group-item>
</x-button-group>
```

## Social Buttons

### 7. Social Button Component

```blade
{{-- resources/views/components/social-button.blade.php --}}
@props([
    'provider' => 'google',
    'size' => 'default'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors';

$providerClasses = [
    'facebook' => 'bg-[#1877F2] hover:bg-[#166FE5] text-white focus:ring-[#1877F2]',
    'twitter' => 'bg-[#1DA1F2] hover:bg-[#1A91DA] text-white focus:ring-[#1DA1F2]',
    'google' => 'bg-[#EA4335] hover:bg-[#D73925] text-white focus:ring-[#EA4335]',
    'github' => 'bg-[#333333] hover:bg-[#2B2B2B] text-white focus:ring-[#333333]',
];

$sizeClasses = [
    'sm' => 'px-3 py-1.5 text-sm',
    'default' => 'px-4 py-2',
    'lg' => 'px-6 py-3 text-lg',
];

$classes = $baseClasses . ' ' . $providerClasses[$provider] . ' ' . $sizeClasses[$size];
@endphp

<button {{ $attributes->merge(['class' => $classes]) }}>
    @include("icons.{$provider}", ['class' => 'w-5 h-5 mr-2'])
    {{ $slot ?: ucfirst($provider) }}
</button>
```

### Social Button Examples:

```blade
<x-social-button provider="facebook">Sign in with Facebook</x-social-button>
<x-social-button provider="google">Sign in with Google</x-social-button>
<x-social-button provider="github">Sign in with GitHub</x-social-button>
<x-social-button provider="twitter">Sign in with Twitter</x-social-button>
```

## Props & Configuration

### Button Component Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | String | 'primary' | Button style (primary, secondary, success, danger, warning, info) |
| `size` | String | 'default' | Button size (xs, sm, default, lg, xl) |
| `disabled` | Boolean | false | Disable the button |
| `loading` | Boolean | false | Show loading state |
| `type` | String | 'button' | HTML button type |

### Icon Button Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `icon` | String | null | Icon name to display |
| `iconPosition` | String | 'left' | Icon position (left, right) |
| `rounded` | Boolean | false | Make button fully rounded |

### Social Button Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `provider` | String | 'google' | Social provider (facebook, twitter, google, github) |

## Examples

### Form Buttons

```blade
{{-- resources/views/components/form-buttons.blade.php --}}
<div class="flex justify-end space-x-3">
    <x-button variant="secondary" type="button" onclick="window.history.back()">
        Cancel
    </x-button>
    
    <x-button variant="secondary" type="button">
        Save as Draft
    </x-button>
    
    <x-button-loading 
        :loading="$isSubmitting" 
        loading-text="Creating..." 
        type="submit"
        variant="primary"
    >
        Create Product
    </x-button-loading>
</div>
```

### Action Buttons

```blade
{{-- Table row actions --}}
<div class="flex justify-end space-x-2">
    <x-icon-button 
        icon="eye" 
        variant="primary" 
        rounded 
        size="sm"
        onclick="viewRecord({{ $record->id }})"
        title="View"
    />
    
    <x-icon-button 
        icon="edit" 
        variant="secondary" 
        rounded 
        size="sm"
        onclick="editRecord({{ $record->id }})"
        title="Edit"
    />
    
    <x-icon-button 
        icon="trash" 
        variant="danger" 
        rounded 
        size="sm"
        onclick="deleteRecord({{ $record->id }})"
        title="Delete"
    />
</div>
```

### Modal Buttons

```blade
{{-- Modal footer buttons --}}
<div class="bg-gray-50 dark:bg-gray-700 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse">
    <x-button 
        variant="primary" 
        class="w-full sm:ml-3 sm:w-auto"
        onclick="confirmAction()"
    >
        Confirm
    </x-button>
    
    <x-button 
        variant="secondary" 
        class="mt-3 w-full sm:mt-0 sm:w-auto"
        onclick="closeModal()"
    >
        Cancel
    </x-button>
</div>
```

### Loading States

```blade
{{-- Different loading button examples --}}
<div class="space-y-4">
    <x-button-loading 
        :loading="$saving" 
        loading-text="Saving..."
        wire:click="save"
    >
        Save Changes
    </x-button-loading>
    
    <x-button-loading 
        :loading="$deleting" 
        loading-text="Deleting..."
        variant="danger"
        wire:click="delete"
    >
        Delete Item
    </x-button-loading>
    
    <x-button-loading 
        :loading="$submitting" 
        loading-text="Processing..."
        variant="success"
        size="lg"
        wire:click="submit"
    >
        Submit Form
    </x-button-loading>
</div>
```

## Accessibility Features

All button components include:
- Proper focus management with visible focus rings
- Keyboard navigation support
- ARIA attributes where appropriate
- Disabled state handling
- Screen reader friendly text

## Dark Mode Support

All button components automatically adapt to dark mode using Tailwind's dark mode classes, ensuring consistent appearance across themes.

## Best Practices

1. **Use semantic button types** - Set appropriate `type` attribute for form buttons
2. **Provide loading states** - Show feedback during async operations
3. **Use consistent variants** - Stick to your design system's color scheme
4. **Add tooltips for icon-only buttons** - Ensure accessibility
5. **Group related actions** - Use button groups for related functionality
6. **Test keyboard navigation** - Ensure all buttons are keyboard accessible

## Integration with Livewire

```blade
{{-- Livewire component example --}}
<div>
    <x-button-loading 
        :loading="$processing" 
        loading-text="Processing..."
        wire:click="processData"
        variant="primary"
    >
        Process Data
    </x-button-loading>
    
    <x-button 
        variant="secondary"
        wire:click="$refresh"
    >
        Refresh
    </x-button>
    
    <x-button 
        variant="danger"
        wire:click="clearData"
        wire:confirm="Are you sure you want to clear all data?"
    >
        Clear Data
    </x-button>
</div>
```></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#props--configuration">Props &amp; Configuration</a></li>
<li><a href="https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#examples">Examples</a></li>
</ul>
<h2>Basic Usage</h2>
<h3>Simple Button</h3>
<pre><code class="language-blade">&lt;x-button&gt;Click Me&lt;/x-button&gt;
</code></pre>
<h3>Button with Variant</h3>
<pre><code class="language-blade">&lt;x-button variant="primary"&gt;Primary Button&lt;/x-button&gt;
&lt;x-button variant="secondary"&gt;Secondary Button&lt;/x-button&gt;
&lt;x-button variant="success"&gt;Success Button&lt;/x-button&gt;
</code></pre>
<h2>Button Variants</h2>
<h3>1. Primary Buttons</h3>
<pre><code class="language-blade">{{-- resources/views/components/button.blade.php --}}
@props([
    'variant' =&gt; 'primary',
    'size' =&gt; 'default',
    'disabled' =&gt; false,
    'loading' =&gt; false,
    'type' =&gt; 'button'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors disabled:opacity-50 disabled:cursor-not-allowed';

$variantClasses = [
    'primary' =&gt; 'bg-blue-600 hover:bg-blue-700 text-white focus:ring-blue-500',
    'secondary' =&gt; 'bg-gray-200 hover:bg-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-300 focus:ring-gray-500',
    'success' =&gt; 'bg-green-600 hover:bg-green-700 text-white focus:ring-green-500',
    'danger' =&gt; 'bg-red-600 hover:bg-red-700 text-white focus:ring-red-500',
    'warning' =&gt; 'bg-yellow-500 hover:bg-yellow-600 text-white focus:ring-yellow-500',
    'info' =&gt; 'bg-indigo-600 hover:bg-indigo-700 text-white focus:ring-indigo-500',
];

$sizeClasses = [
    'xs' =&gt; 'px-2.5 py-1.5 text-xs',
    'sm' =&gt; 'px-3 py-1.5 text-sm',
    'default' =&gt; 'px-4 py-2 text-base',
    'lg' =&gt; 'px-5 py-2.5 text-lg',
    'xl' =&gt; 'px-6 py-3 text-xl',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
@endphp

&lt;button 
    {{ $attributes-&gt;merge(['type' =&gt; $type, 'class' =&gt; $classes]) }}
    @if($disabled) disabled @endif
&gt;
    @if($loading)
        &lt;svg class="animate-spin -ml-1 mr-2 h-4 w-4 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"&gt;
            &lt;circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"&gt;&lt;/circle&gt;
            &lt;path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"&gt;&lt;/path&gt;
        &lt;/svg&gt;
    @endif
    {{ $slot }}
&lt;/button&gt;
</code></pre>
<h3>2. Outline Buttons</h3>
<pre><code class="language-blade">{{-- resources/views/components/button-outline.blade.php --}}
@props([
    'variant' =&gt; 'primary',
    'size' =&gt; 'default',
    'disabled' =&gt; false,
    'type' =&gt; 'button'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors border disabled:opacity-50 disabled:cursor-not-allowed';

$variantClasses = [
    'primary' =&gt; 'border-blue-600 text-blue-600 hover:bg-blue-50 dark:hover:bg-blue-900/20 dark:text-blue-400 dark:border-blue-400 focus:ring-blue-500',
    'secondary' =&gt; 'border-gray-600 text-gray-600 hover:bg-gray-50 dark:hover:bg-gray-700/50 dark:text-gray-400 dark:border-gray-400 focus:ring-gray-500',
    'success' =&gt; 'border-green-600 text-green-600 hover:bg-green-50 dark:hover:bg-green-900/20 dark:text-green-400 dark:border-green-400 focus:ring-green-500',
    'danger' =&gt; 'border-red-600 text-red-600 hover:bg-red-50 dark:hover:bg-red-900/20 dark:text-red-400 dark:border-red-400 focus:ring-red-500',
    'warning' =&gt; 'border-yellow-500 text-yellow-500 hover:bg-yellow-50 dark:hover:bg-yellow-900/20 dark:text-yellow-400 dark:border-yellow-400 focus:ring-yellow-500',
    'info' =&gt; 'border-indigo-600 text-indigo-600 hover:bg-indigo-50 dark:hover:bg-indigo-900/20 dark:text-indigo-400 dark:border-indigo-400 focus:ring-indigo-500',
];

$sizeClasses = [
    'xs' =&gt; 'px-2.5 py-1.5 text-xs',
    'sm' =&gt; 'px-3 py-1.5 text-sm',
    'default' =&gt; 'px-4 py-2 text-base',
    'lg' =&gt; 'px-5 py-2.5 text-lg',
    'xl' =&gt; 'px-6 py-3 text-xl',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
@endphp

&lt;button 
    {{ $attributes-&gt;merge(['type' =&gt; $type, 'class' =&gt; $classes]) }}
    @if($disabled) disabled @endif
&gt;
    {{ $slot }}
&lt;/button&gt;
</code></pre>
<h2>Button Sizes</h2>
<pre><code class="language-blade">&lt;!-- Extra Small --&gt;
&lt;x-button size="xs"&gt;Extra Small&lt;/x-button&gt;

&lt;!-- Small --&gt;
&lt;x-button size="sm"&gt;Small&lt;/x-button&gt;

&lt;!-- Default --&gt;
&lt;x-button&gt;Default&lt;/x-button&gt;

&lt;!-- Large --&gt;
&lt;x-button size="lg"&gt;Large&lt;/x-button&gt;

&lt;!-- Extra Large --&gt;
&lt;x-button size="xl"&gt;Extra Large&lt;/x-button&gt;
</code></pre>
<h2>Button States</h2>
<h3>3. Loading Button</h3>
<pre><code class="language-blade">{{-- resources/views/components/button-loading.blade.php --}}
@props([
    'loading' =&gt; false,
    'loadingText' =&gt; 'Loading...',
    'variant' =&gt; 'primary'
])

&lt;x-button :variant="$variant" :loading="$loading" {{ $attributes }}&gt;
    @if($loading)
        {{ $loadingText }}
    @else
        {{ $slot }}
    @endif
&lt;/x-button&gt;
</code></pre>
<h3>Usage Example:</h3>
<pre><code class="language-blade">&lt;x-button-loading 
    :loading="$isSubmitting" 
    loading-text="Saving..." 
    wire:click="save"
    variant="primary"
&gt;
    Save Changes
&lt;/x-button-loading&gt;
</code></pre>
<h2>Icon Buttons</h2>
<h3>4. Icon Button Component</h3>
<pre><code class="language-blade">{{-- resources/views/components/icon-button.blade.php --}}
@props([
    'icon' =&gt; null,
    'iconPosition' =&gt; 'left',
    'variant' =&gt; 'primary',
    'size' =&gt; 'default',
    'rounded' =&gt; false
])

@php
$roundedClass = $rounded ? 'rounded-full p-2' : 'rounded-md';
$baseClasses = "inline-flex items-center justify-center font-medium focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors $roundedClass";

$variantClasses = [
    'primary' =&gt; 'bg-blue-600 hover:bg-blue-700 text-white focus:ring-blue-500',
    'secondary' =&gt; 'bg-gray-200 hover:bg-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-300 focus:ring-gray-500',
    'success' =&gt; 'bg-green-600 hover:bg-green-700 text-white focus:ring-green-500',
    'danger' =&gt; 'bg-red-600 hover:bg-red-700 text-white focus:ring-red-500',
];

$sizeClasses = [
    'sm' =&gt; $rounded ? 'p-1.5' : 'px-2.5 py-1.5 text-sm',
    'default' =&gt; $rounded ? 'p-2' : 'px-4 py-2',
    'lg' =&gt; $rounded ? 'p-3' : 'px-5 py-2.5 text-lg',
];

$iconSizeClasses = [
    'sm' =&gt; 'h-4 w-4',
    'default' =&gt; 'h-5 w-5',
    'lg' =&gt; 'h-6 w-6',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
$iconSize = $iconSizeClasses[$size];
@endphp

&lt;button {{ $attributes-&gt;merge(['class' =&gt; $classes]) }}&gt;
    @if($icon &amp;&amp; $iconPosition === 'left')
        @include("icons.{$icon}", ['class' =&gt; $iconSize . ($slot-&gt;isEmpty() ? '' : ' mr-2')])
    @endif
    
    {{ $slot }}
    
    @if($icon &amp;&amp; $iconPosition === 'right')
        @include("icons.{$icon}", ['class' =&gt; $iconSize . ($slot-&gt;isEmpty() ? '' : ' ml-2')])
    @endif
&lt;/button&gt;
</code></pre>
<h3>Icon Button Examples:</h3>
<pre><code class="language-blade">&lt;!-- Icon only buttons --&gt;
&lt;x-icon-button icon="plus" variant="primary" rounded /&gt;
&lt;x-icon-button icon="x" variant="secondary" rounded /&gt;
&lt;x-icon-button icon="check" variant="success" rounded /&gt;
&lt;x-icon-button icon="trash" variant="danger" rounded /&gt;

&lt;!-- Buttons with icons and text --&gt;
&lt;x-icon-button icon="plus" variant="primary"&gt;Add Item&lt;/x-icon-button&gt;
&lt;x-icon-button icon="save" variant="success"&gt;Save&lt;/x-icon-button&gt;
&lt;x-icon-button icon="trash" variant="danger" icon-position="right"&gt;Delete&lt;/x-icon-button&gt;
</code></pre>
<h2>Button Groups</h2>
<h3>5. Button Group Component</h3>
<pre><code class="language-blade">{{-- resources/views/components/button-group.blade.php --}}
@props(['vertical' =&gt; false])

@php
$classes = $vertical 
    ? 'inline-flex flex-col rounded-md shadow-sm' 
    : 'inline-flex rounded-md shadow-sm';
@endphp

&lt;div {{ $attributes-&gt;merge(['class' =&gt; $classes, 'role' =&gt; 'group']) }}&gt;
    {{ $slot }}
&lt;/div&gt;
</code></pre>
<h3>6. Button Group Item</h3>
<pre><code class="language-blade">{{-- resources/views/components/button-group-item.blade.php --}}
@props([
    'first' =&gt; false,
    'last' =&gt; false,
    'active' =&gt; false,
    'variant' =&gt; 'secondary'
])

@php
$baseClasses = 'relative inline-flex items-center px-4 py-2 text-sm font-medium focus:z-10 focus:outline-none focus:ring-2 focus:ring-blue-500';

$positionClasses = match(true) {
    $first =&gt; 'rounded-l-lg border',
    $last =&gt; 'rounded-r-lg border-t border-r border-b',
    default =&gt; 'border-t border-b border-r'
};

$variantClasses = $active 
    ? 'bg-blue-100 text-blue-700 dark:bg-blue-900/30 dark:text-blue-400 border-blue-500'
    : 'bg-white dark:bg-gray-700 text-gray-700 dark:text-gray-300 border-gray-200 dark:border-gray-600 hover:bg-gray-50 dark:hover:bg-gray-600';

$classes = $baseClasses . ' ' . $positionClasses . ' ' . $variantClasses;
@endphp

&lt;button {{ $attributes-&gt;merge(['class' =&gt; $classes]) }}&gt;
    {{ $slot }}
&lt;/button&gt;
</code></pre>
<h3>Button Group Examples:</h3>
<pre><code class="language-blade">&lt;!-- Horizontal Button Group --&gt;
&lt;x-button-group&gt;
    &lt;x-button-group-item first active&gt;Day&lt;/x-button-group-item&gt;
    &lt;x-button-group-item&gt;Week&lt;/x-button-group-item&gt;
    &lt;x-button-group-item last&gt;Month&lt;/x-button-group-item&gt;
&lt;/x-button-group&gt;

&lt;!-- Icon Button Group --&gt;
&lt;x-button-group&gt;
    &lt;x-button-group-item first&gt;
        &lt;x-icon name="list" class="h-5 w-5" /&gt;
    &lt;/x-button-group-item&gt;
    &lt;x-button-group-item&gt;
        &lt;x-icon name="grid" class="h-5 w-5" /&gt;
    &lt;/x-button-group-item&gt;
    &lt;x-button-group-item last&gt;
        &lt;x-icon name="table" class="h-5 w-5" /&gt;
    &lt;/x-button-group-item&gt;
&lt;/x-button-group&gt;
</code></pre>
<h2>Social Buttons</h2>
<h3>7. Social Button Component</h3>
<pre><code class="language-blade">{{-- resources/views/components/social-button.blade.php --}}
@props([
    'provider' =&gt; 'google',
    'size' =&gt; 'default'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors';

$providerClasses = [
    'facebook' =&gt; 'bg-[#1877F2] hover:bg-[#166FE5] text-white focus:ring-[#1877F2]',
    'twitter' =&gt; 'bg-[#1DA1F2] hover:bg-[#1A91DA] text-white focus:ring-[#1DA1F2]',
    'google' =&gt; 'bg-[#EA4335] hover:bg-[#D73925] text-white focus:ring-[#EA4335]',
    'github' =&gt; 'bg-[#333333] hover:bg-[#2B2B2B] text-white focus:ring-[#333333]',
];

$sizeClasses = [
    'sm' =&gt; 'px-3 py-1.5 text-sm',
    'default' =&gt; 'px-4 py-2',
    'lg' =&gt; 'px-6 py-3 text-lg',
];

$classes = $baseClasses . ' ' . $providerClasses[$provider] . ' ' . $sizeClasses[$size];
@endphp

&lt;button {{ $attributes-&gt;merge(['class' =&gt; $classes]) }}&gt;
    @include("icons.{$provider}", ['class' =&gt; 'w-5 h-5 mr-2'])
    {{ $slot ?: ucfirst($provider) }}
&lt;/button&gt;
</code></pre>
<h3>Social Button Examples:</h3>
<pre><code class="language-blade">&lt;x-social-button provider="facebook"&gt;Sign in with Facebook&lt;/x-social-button&gt;
&lt;x-social-button provider="google"&gt;Sign in with Google&lt;/x-social-button&gt;
&lt;x-social-button provider="github"&gt;Sign in with GitHub&lt;/x-social-button&gt;
&lt;x-social-button provider="twitter"&gt;Sign in with Twitter&lt;/x-social-button&gt;
</code></pre>
<h2>Props &amp; Configuration</h2>
<h3>Button Component Props</h3>

Prop | Type | Default | Description
-- | -- | -- | --
variant | String | 'primary' | Button style (primary, secondary, success, danger, warning, info)
size | String | 'default' | Button size (xs, sm, default, lg, xl)
disabled | Boolean | false | Disable the button
loading | Boolean | false | Show loading state
type | String | 'button' | HTML button type


<h2>Examples</h2>
<h3>Form Buttons</h3>
<pre><code class="language-blade">{{-- resources/views/components/form-buttons.blade.php --}}
&lt;div class="flex justify-end space-x-3"&gt;
    &lt;x-button variant="secondary" type="button" onclick="window.history.back()"&gt;
        Cancel
    &lt;/x-button&gt;
    
    &lt;x-button variant="secondary" type="button"&gt;
        Save as Draft
    &lt;/x-button&gt;
    
    &lt;x-button-loading 
        :loading="$isSubmitting" 
        loading-text="Creating..." 
        type="submit"
        variant="primary"
    &gt;
        Create Product
    &lt;/x-button-loading&gt;
&lt;/div&gt;
</code></pre>
<h3>Action Buttons</h3>
<pre><code class="language-blade">{{-- Table row actions --}}
&lt;div class="flex justify-end space-x-2"&gt;
    &lt;x-icon-button 
        icon="eye" 
        variant="primary" 
        rounded 
        size="sm"
        onclick="viewRecord({{ $record-&gt;id }})"
        title="View"
    /&gt;
    
    &lt;x-icon-button 
        icon="edit" 
        variant="secondary" 
        rounded 
        size="sm"
        onclick="editRecord({{ $record-&gt;id }})"
        title="Edit"
    /&gt;
    
    &lt;x-icon-button 
        icon="trash" 
        variant="danger" 
        rounded 
        size="sm"
        onclick="deleteRecord({{ $record-&gt;id }})"
        title="Delete"
    /&gt;
&lt;/div&gt;
</code></pre>
<h3>Modal Buttons</h3>
<pre><code class="language-blade">{{-- Modal footer buttons --}}
&lt;div class="bg-gray-50 dark:bg-gray-700 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse"&gt;
    &lt;x-button 
        variant="primary" 
        class="w-full sm:ml-3 sm:w-auto"
        onclick="confirmAction()"
    &gt;
        Confirm
    &lt;/x-button&gt;
    
    &lt;x-button 
        variant="secondary" 
        class="mt-3 w-full sm:mt-0 sm:w-auto"
        onclick="closeModal()"
    &gt;
        Cancel
    &lt;/x-button&gt;
&lt;/div&gt;
</code></pre>
<h3>Loading States</h3>
<pre><code class="language-blade">{{-- Different loading button examples --}}
&lt;div class="space-y-4"&gt;
    &lt;x-button-loading 
        :loading="$saving" 
        loading-text="Saving..."
        wire:click="save"
    &gt;
        Save Changes
    &lt;/x-button-loading&gt;
    
    &lt;x-button-loading 
        :loading="$deleting" 
        loading-text="Deleting..."
        variant="danger"
        wire:click="delete"
    &gt;
        Delete Item
    &lt;/x-button-loading&gt;
    
    &lt;x-button-loading 
        :loading="$submitting" 
        loading-text="Processing..."
        variant="success"
        size="lg"
        wire:click="submit"
    &gt;
        Submit Form
    &lt;/x-button-loading&gt;
&lt;/div&gt;
</code></pre>
<h2>Accessibility Features</h2>
<p>All button components include:</p>
<ul>
<li>Proper focus management with visible focus rings</li>
<li>Keyboard navigation support</li>
<li>ARIA attributes where appropriate</li>
<li>Disabled state handling</li>
<li>Screen reader friendly text</li>
</ul>
<h2>Dark Mode Support</h2>
<p>All button components automatically adapt to dark mode using Tailwind's dark mode classes, ensuring consistent appearance across themes.</p>
<h2>Best Practices</h2>
<ol>
<li><strong>Use semantic button types</strong> - Set appropriate <code>type</code> attribute for form buttons</li>
<li><strong>Provide loading states</strong> - Show feedback during async operations</li>
<li><strong>Use consistent variants</strong> - Stick to your design system's color scheme</li>
<li><strong>Add tooltips for icon-only buttons</strong> - Ensure accessibility</li>
<li><strong>Group related actions</strong> - Use button groups for related functionality</li>
<li><strong>Test keyboard navigation</strong> - Ensure all buttons are keyboard accessible</li>
</ol>
<h2>Integration with Livewire</h2>
<pre><code class="language-blade">{{-- Livewire component example --}}
&lt;div&gt;
    &lt;x-button-loading 
        :loading="$processing" 
        loading-text="Processing..."
        wire:click="processData"
        variant="primary"
    &gt;
        Process Data
    &lt;/x-button-loading&gt;
    
    &lt;x-button 
        variant="secondary"
        wire:click="$refresh"
    &gt;
        Refresh
    &lt;/x-button&gt;
    
    &lt;x-button 
        variant="danger"
        wire:click="clearData"
        wire:confirm="Are you sure you want to clear all data?"
    &gt;
        Clear Data
    &lt;/x-button&gt;
&lt;/div&gt;
</code></pre></body></html># Buttons Component Documentation

## Overview

The AdminDash starter kit provides a comprehensive set of button components with various styles, sizes, states, and interactive features. All buttons support dark mode and include accessibility features.

## Table of Contents

- [[Basic Usage](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#basic-usage)](#basic-usage)
- [[Button Variants](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-variants)](#button-variants)
- [[Button Sizes](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-sizes)](#button-sizes)
- [[Button States](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-states)](#button-states)
- [[Icon Buttons](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#icon-buttons)](#icon-buttons)
- [[Button Groups](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#button-groups)](#button-groups)
- [[Social Buttons](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#social-buttons)](#social-buttons)
- [[Props & Configuration](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#props--configuration)](#props--configuration)
- [[Examples](https://claude.ai/chat/e56976dd-faa2-4168-8c3b-741fdbd5cf0f#examples)](#examples)

## Basic Usage

### Simple Button

```blade
<x-button>Click Me</x-button>
```

### Button with Variant

```blade
<x-button variant="primary">Primary Button</x-button>
<x-button variant="secondary">Secondary Button</x-button>
<x-button variant="success">Success Button</x-button>
```

## Button Variants

### 1. Primary Buttons

```blade
{{-- resources/views/components/button.blade.php --}}
@props([
    'variant' => 'primary',
    'size' => 'default',
    'disabled' => false,
    'loading' => false,
    'type' => 'button'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors disabled:opacity-50 disabled:cursor-not-allowed';

$variantClasses = [
    'primary' => 'bg-blue-600 hover:bg-blue-700 text-white focus:ring-blue-500',
    'secondary' => 'bg-gray-200 hover:bg-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-300 focus:ring-gray-500',
    'success' => 'bg-green-600 hover:bg-green-700 text-white focus:ring-green-500',
    'danger' => 'bg-red-600 hover:bg-red-700 text-white focus:ring-red-500',
    'warning' => 'bg-yellow-500 hover:bg-yellow-600 text-white focus:ring-yellow-500',
    'info' => 'bg-indigo-600 hover:bg-indigo-700 text-white focus:ring-indigo-500',
];

$sizeClasses = [
    'xs' => 'px-2.5 py-1.5 text-xs',
    'sm' => 'px-3 py-1.5 text-sm',
    'default' => 'px-4 py-2 text-base',
    'lg' => 'px-5 py-2.5 text-lg',
    'xl' => 'px-6 py-3 text-xl',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
@endphp

<button 
    {{ $attributes->merge(['type' => $type, 'class' => $classes]) }}
    @if($disabled) disabled @endif
>
    @if($loading)
        <svg class="animate-spin -ml-1 mr-2 h-4 w-4 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
        </svg>
    @endif
    {{ $slot }}
</button>
```

### 2. Outline Buttons

```blade
{{-- resources/views/components/button-outline.blade.php --}}
@props([
    'variant' => 'primary',
    'size' => 'default',
    'disabled' => false,
    'type' => 'button'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors border disabled:opacity-50 disabled:cursor-not-allowed';

$variantClasses = [
    'primary' => 'border-blue-600 text-blue-600 hover:bg-blue-50 dark:hover:bg-blue-900/20 dark:text-blue-400 dark:border-blue-400 focus:ring-blue-500',
    'secondary' => 'border-gray-600 text-gray-600 hover:bg-gray-50 dark:hover:bg-gray-700/50 dark:text-gray-400 dark:border-gray-400 focus:ring-gray-500',
    'success' => 'border-green-600 text-green-600 hover:bg-green-50 dark:hover:bg-green-900/20 dark:text-green-400 dark:border-green-400 focus:ring-green-500',
    'danger' => 'border-red-600 text-red-600 hover:bg-red-50 dark:hover:bg-red-900/20 dark:text-red-400 dark:border-red-400 focus:ring-red-500',
    'warning' => 'border-yellow-500 text-yellow-500 hover:bg-yellow-50 dark:hover:bg-yellow-900/20 dark:text-yellow-400 dark:border-yellow-400 focus:ring-yellow-500',
    'info' => 'border-indigo-600 text-indigo-600 hover:bg-indigo-50 dark:hover:bg-indigo-900/20 dark:text-indigo-400 dark:border-indigo-400 focus:ring-indigo-500',
];

$sizeClasses = [
    'xs' => 'px-2.5 py-1.5 text-xs',
    'sm' => 'px-3 py-1.5 text-sm',
    'default' => 'px-4 py-2 text-base',
    'lg' => 'px-5 py-2.5 text-lg',
    'xl' => 'px-6 py-3 text-xl',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
@endphp

<button 
    {{ $attributes->merge(['type' => $type, 'class' => $classes]) }}
    @if($disabled) disabled @endif
>
    {{ $slot }}
</button>
```

## Button Sizes

```blade
<!-- Extra Small -->
<x-button size="xs">Extra Small</x-button>

<!-- Small -->
<x-button size="sm">Small</x-button>

<!-- Default -->
<x-button>Default</x-button>

<!-- Large -->
<x-button size="lg">Large</x-button>

<!-- Extra Large -->
<x-button size="xl">Extra Large</x-button>
```

## Button States

### 3. Loading Button

```blade
{{-- resources/views/components/button-loading.blade.php --}}
@props([
    'loading' => false,
    'loadingText' => 'Loading...',
    'variant' => 'primary'
])

<x-button :variant="$variant" :loading="$loading" {{ $attributes }}>
    @if($loading)
        {{ $loadingText }}
    @else
        {{ $slot }}
    @endif
</x-button>
```

### Usage Example:
```blade
<x-button-loading 
    :loading="$isSubmitting" 
    loading-text="Saving..." 
    wire:click="save"
    variant="primary"
>
    Save Changes
</x-button-loading>
```

## Icon Buttons

### 4. Icon Button Component

```blade
{{-- resources/views/components/icon-button.blade.php --}}
@props([
    'icon' => null,
    'iconPosition' => 'left',
    'variant' => 'primary',
    'size' => 'default',
    'rounded' => false
])

@php
$roundedClass = $rounded ? 'rounded-full p-2' : 'rounded-md';
$baseClasses = "inline-flex items-center justify-center font-medium focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors $roundedClass";

$variantClasses = [
    'primary' => 'bg-blue-600 hover:bg-blue-700 text-white focus:ring-blue-500',
    'secondary' => 'bg-gray-200 hover:bg-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-300 focus:ring-gray-500',
    'success' => 'bg-green-600 hover:bg-green-700 text-white focus:ring-green-500',
    'danger' => 'bg-red-600 hover:bg-red-700 text-white focus:ring-red-500',
];

$sizeClasses = [
    'sm' => $rounded ? 'p-1.5' : 'px-2.5 py-1.5 text-sm',
    'default' => $rounded ? 'p-2' : 'px-4 py-2',
    'lg' => $rounded ? 'p-3' : 'px-5 py-2.5 text-lg',
];

$iconSizeClasses = [
    'sm' => 'h-4 w-4',
    'default' => 'h-5 w-5',
    'lg' => 'h-6 w-6',
];

$classes = $baseClasses . ' ' . $variantClasses[$variant] . ' ' . $sizeClasses[$size];
$iconSize = $iconSizeClasses[$size];
@endphp

<button {{ $attributes->merge(['class' => $classes]) }}>
    @if($icon && $iconPosition === 'left')
        @include("icons.{$icon}", ['class' => $iconSize . ($slot->isEmpty() ? '' : ' mr-2')])
    @endif
    
    {{ $slot }}
    
    @if($icon && $iconPosition === 'right')
        @include("icons.{$icon}", ['class' => $iconSize . ($slot->isEmpty() ? '' : ' ml-2')])
    @endif
</button>
```

### Icon Button Examples:

```blade
<!-- Icon only buttons -->
<x-icon-button icon="plus" variant="primary" rounded />
<x-icon-button icon="x" variant="secondary" rounded />
<x-icon-button icon="check" variant="success" rounded />
<x-icon-button icon="trash" variant="danger" rounded />

<!-- Buttons with icons and text -->
<x-icon-button icon="plus" variant="primary">Add Item</x-icon-button>
<x-icon-button icon="save" variant="success">Save</x-icon-button>
<x-icon-button icon="trash" variant="danger" icon-position="right">Delete</x-icon-button>
```

## Button Groups

### 5. Button Group Component

```blade
{{-- resources/views/components/button-group.blade.php --}}
@props(['vertical' => false])

@php
$classes = $vertical 
    ? 'inline-flex flex-col rounded-md shadow-sm' 
    : 'inline-flex rounded-md shadow-sm';
@endphp

<div {{ $attributes->merge(['class' => $classes, 'role' => 'group']) }}>
    {{ $slot }}
</div>
```

### 6. Button Group Item

```blade
{{-- resources/views/components/button-group-item.blade.php --}}
@props([
    'first' => false,
    'last' => false,
    'active' => false,
    'variant' => 'secondary'
])

@php
$baseClasses = 'relative inline-flex items-center px-4 py-2 text-sm font-medium focus:z-10 focus:outline-none focus:ring-2 focus:ring-blue-500';

$positionClasses = match(true) {
    $first => 'rounded-l-lg border',
    $last => 'rounded-r-lg border-t border-r border-b',
    default => 'border-t border-b border-r'
};

$variantClasses = $active 
    ? 'bg-blue-100 text-blue-700 dark:bg-blue-900/30 dark:text-blue-400 border-blue-500'
    : 'bg-white dark:bg-gray-700 text-gray-700 dark:text-gray-300 border-gray-200 dark:border-gray-600 hover:bg-gray-50 dark:hover:bg-gray-600';

$classes = $baseClasses . ' ' . $positionClasses . ' ' . $variantClasses;
@endphp

<button {{ $attributes->merge(['class' => $classes]) }}>
    {{ $slot }}
</button>
```

### Button Group Examples:

```blade
<!-- Horizontal Button Group -->
<x-button-group>
    <x-button-group-item first active>Day</x-button-group-item>
    <x-button-group-item>Week</x-button-group-item>
    <x-button-group-item last>Month</x-button-group-item>
</x-button-group>

<!-- Icon Button Group -->
<x-button-group>
    <x-button-group-item first>
        <x-icon name="list" class="h-5 w-5" />
    </x-button-group-item>
    <x-button-group-item>
        <x-icon name="grid" class="h-5 w-5" />
    </x-button-group-item>
    <x-button-group-item last>
        <x-icon name="table" class="h-5 w-5" />
    </x-button-group-item>
</x-button-group>
```

## Social Buttons

### 7. Social Button Component

```blade
{{-- resources/views/components/social-button.blade.php --}}
@props([
    'provider' => 'google',
    'size' => 'default'
])

@php
$baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 transition-colors';

$providerClasses = [
    'facebook' => 'bg-[#1877F2] hover:bg-[#166FE5] text-white focus:ring-[#1877F2]',
    'twitter' => 'bg-[#1DA1F2] hover:bg-[#1A91DA] text-white focus:ring-[#1DA1F2]',
    'google' => 'bg-[#EA4335] hover:bg-[#D73925] text-white focus:ring-[#EA4335]',
    'github' => 'bg-[#333333] hover:bg-[#2B2B2B] text-white focus:ring-[#333333]',
];

$sizeClasses = [
    'sm' => 'px-3 py-1.5 text-sm',
    'default' => 'px-4 py-2',
    'lg' => 'px-6 py-3 text-lg',
];

$classes = $baseClasses . ' ' . $providerClasses[$provider] . ' ' . $sizeClasses[$size];
@endphp

<button {{ $attributes->merge(['class' => $classes]) }}>
    @include("icons.{$provider}", ['class' => 'w-5 h-5 mr-2'])
    {{ $slot ?: ucfirst($provider) }}
</button>
```

### Social Button Examples:

```blade
<x-social-button provider="facebook">Sign in with Facebook</x-social-button>
<x-social-button provider="google">Sign in with Google</x-social-button>
<x-social-button provider="github">Sign in with GitHub</x-social-button>
<x-social-button provider="twitter">Sign in with Twitter</x-social-button>
```

## Props & Configuration

### Button Component Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | String | 'primary' | Button style (primary, secondary, success, danger, warning, info) |
| `size` | String | 'default' | Button size (xs, sm, default, lg, xl) |
| `disabled` | Boolean | false | Disable the button |
| `loading` | Boolean | false | Show loading state |
| `type` | String | 'button' | HTML button type |

### Icon Button Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `icon` | String | null | Icon name to display |
| `iconPosition` | String | 'left' | Icon position (left, right) |
| `rounded` | Boolean | false | Make button fully rounded |

### Social Button Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `provider` | String | 'google' | Social provider (facebook, twitter, google, github) |

## Examples

### Form Buttons

```blade
{{-- resources/views/components/form-buttons.blade.php --}}
<div class="flex justify-end space-x-3">
    <x-button variant="secondary" type="button" onclick="window.history.back()">
        Cancel
    </x-button>
    
    <x-button variant="secondary" type="button">
        Save as Draft
    </x-button>
    
    <x-button-loading 
        :loading="$isSubmitting" 
        loading-text="Creating..." 
        type="submit"
        variant="primary"
    >
        Create Product
    </x-button-loading>
</div>
```

### Action Buttons

```blade
{{-- Table row actions --}}
<div class="flex justify-end space-x-2">
    <x-icon-button 
        icon="eye" 
        variant="primary" 
        rounded 
        size="sm"
        onclick="viewRecord({{ $record->id }})"
        title="View"
    />
    
    <x-icon-button 
        icon="edit" 
        variant="secondary" 
        rounded 
        size="sm"
        onclick="editRecord({{ $record->id }})"
        title="Edit"
    />
    
    <x-icon-button 
        icon="trash" 
        variant="danger" 
        rounded 
        size="sm"
        onclick="deleteRecord({{ $record->id }})"
        title="Delete"
    />
</div>
```

### Modal Buttons

```blade
{{-- Modal footer buttons --}}
<div class="bg-gray-50 dark:bg-gray-700 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse">
    <x-button 
        variant="primary" 
        class="w-full sm:ml-3 sm:w-auto"
        onclick="confirmAction()"
    >
        Confirm
    </x-button>
    
    <x-button 
        variant="secondary" 
        class="mt-3 w-full sm:mt-0 sm:w-auto"
        onclick="closeModal()"
    >
        Cancel
    </x-button>
</div>
```

### Loading States

```blade
{{-- Different loading button examples --}}
<div class="space-y-4">
    <x-button-loading 
        :loading="$saving" 
        loading-text="Saving..."
        wire:click="save"
    >
        Save Changes
    </x-button-loading>
    
    <x-button-loading 
        :loading="$deleting" 
        loading-text="Deleting..."
        variant="danger"
        wire:click="delete"
    >
        Delete Item
    </x-button-loading>
    
    <x-button-loading 
        :loading="$submitting" 
        loading-text="Processing..."
        variant="success"
        size="lg"
        wire:click="submit"
    >
        Submit Form
    </x-button-loading>
</div>
```

## Accessibility Features

All button components include:
- Proper focus management with visible focus rings
- Keyboard navigation support
- ARIA attributes where appropriate
- Disabled state handling
- Screen reader friendly text

## Dark Mode Support

All button components automatically adapt to dark mode using Tailwind's dark mode classes, ensuring consistent appearance across themes.

## Best Practices

1. **Use semantic button types** - Set appropriate `type` attribute for form buttons
2. **Provide loading states** - Show feedback during async operations
3. **Use consistent variants** - Stick to your design system's color scheme
4. **Add tooltips for icon-only buttons** - Ensure accessibility
5. **Group related actions** - Use button groups for related functionality
6. **Test keyboard navigation** - Ensure all buttons are keyboard accessible

## Integration with Livewire

```blade
{{-- Livewire component example --}}
<div>
    <x-button-loading 
        :loading="$processing" 
        loading-text="Processing..."
        wire:click="processData"
        variant="primary"
    >
        Process Data
    </x-button-loading>
    
    <x-button 
        variant="secondary"
        wire:click="$refresh"
    >
        Refresh
    </x-button>
    
    <x-button 
        variant="danger"
        wire:click="clearData"
        wire:confirm="Are you sure you want to clear all data?"
    >
        Clear Data
    </x-button>
</div>
```