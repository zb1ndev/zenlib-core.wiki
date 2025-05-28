# zenlib-core Full API Documentation

## Table of Contents
- [Features](#features)
- [Types](#types)
  - [ZEN_RendererAPI](#zen_rendererapi)
  - [ZEN_KeyCode](#zen_keycode)
  - [ZEN_MouseState](#zen_mousestate)
  - [ZEN_EventHandler](#zen_eventhandler)
  - [ZEN_WindowStyle](#zen_windowstyle)
  - [ZEN_VulkanWindowContext](#zen_vulkanwindowcontext)
  - [ZEN_Window](#zen_window)
  - [ZEN_VulkanInfo](#zen_vulkaninfo)
  - [ZEN_VulkenContext](#zen_vulkencontext)
  - [ZEN_CoreContext (Windows only)](#zen_corecontext-windows-only)
- [Callbacks](#callbacks)
- [Core Functions](#core-functions)
  - [Window Management](#window-management)
  - [Input Handling](#input-handling)
  - [Renderer Initialization](#renderer-initialization)
  - [Windows-Specific Functions](#windows-specific-functions)
  - [Vulkan Functions](#vulkan-functions)
  - [Other Renderer Functions](#other-renderer-functions)
- [Macros & Prefix Stripping](#macros--prefix-stripping)
- [Example Usage](#example-usage)

zenlib-core is a lightweight C library for window management, input handling, and renderer abstraction, designed for cross-platform applications. This document provides detailed documentation for all types, callbacks, features, and functions.

---

## Features
- Window creation and management (multi-window support)
- Input handling (keyboard, mouse)
- Renderer API abstraction (Vulkan, OpenGL, DirectX)
- Cross-platform support (Windows, planned: Linux, macOS)
- Customizable window styles and event callbacks

---

## Types

### ZEN_RendererAPI
Renderer backend selection:
- `ZEN_RAPI_None`
- `ZEN_RAPI_OpenGL`
- `ZEN_RAPI_Vulkan`
- `ZEN_RAPI_DirectX`

### ZEN_KeyCode
Enumeration of keyboard keys (letters, numbers, function keys, control keys, arrows, navigation, numpad, symbols, modifiers). Used for input handling.

### ZEN_MouseState
Represents mouse position and button states:
- `ssize_t x, y` — Mouse coordinates
- `bool button_states[3]` — LMB, MMB, RMB
- `bool prev_button_states[3]`

### ZEN_EventHandler
Handles input and window events:
- `bool key_states[107]`, `prev_key_states[107]`
- `ZEN_MouseState mouse_state`
- Callback pointers for key/mouse/window events (see Callbacks below)
- `bool should_close`, `float delta_time`

### ZEN_WindowStyle
Window appearance customization:
- `double border_raduis`
- `void (*custom_toolbar)(void* data, size_t width, size_t height)`

### ZEN_VulkanWindowContext
Vulkan-specific window context:
- `VkSurfaceKHR surface`
- `VkSurfaceCapabilitiesKHR surface_capabilities`
- `size_t surface_format_count`, `VkSurfaceFormatKHR* surface_formats`
- `size_t present_mode_count`, `VkPresentModeKHR* present_modes`
- `size_t swap_chain_image_count`, `VkImage* swap_chain_images`
- `VkSwapchainKHR swap_chain`
- `VkFormat swap_chain_image_format`
- `VkExtent2D swap_chain_extent`
- `size_t swap_chain_image_view_count`, `VkImageView* swap_chain_image_views`

### ZEN_Window
Represents a window:
- `char* class_name`, `const char* title`
- `size_t width, height`
- Platform-specific handles (e.g., HWND, MSG)
- `ZEN_RendererAPI api`
- `ZEN_VulkanWindowContext vk_context`
- `ZEN_WindowStyle style`
- `ZEN_EventHandler event_handler`
- `size_t context_index`

### ZEN_VulkanInfo
Vulkan extension and mode info:
- `size_t instance_extension_count`, `device_extension_count`
- `const char** instance_extensions`, `device_extensions`
- `enum VkPresentModeKHR mode`

### ZEN_VulkenContext
Vulkan global context:
- `bool initialized`
- `uint32_t version`
- `ZEN_VulkanInfo info`
- `VkInstance instance`
- `VkDevice device`, `VkPhysicalDevice physical_device`
- `VkQueue graphics_queue`, `present_queue`
- `ssize_t graphics_family`, `present_family`
- `int (*create_graphics_pipline)(ZEN_Window* window)`
- `void (*destroy_graphics_pipline)(ZEN_Window* window)`

### ZEN_CoreContext (Windows only)
Global context for the application:
- `HINSTANCE h_instance, h_prev_instance`
- `LPSTR lp_cmd_line`
- `int show_cmd`
- `ZEN_Window windows[ZEN_MAX_WINDOWS]`
- `size_t window_count`
- `ZEN_VulkenContext vk_context`

---

## Callbacks

All callbacks are function pointers in `__zencore_context__`, `ZEN_EventHandler` or `ZEN_Window`:
- `void (*on_key_up_callback)(void* data)`
- `void (*on_key_down_callback)(void* data)`
- `void (*on_mouse_move_callback)(void* data)`
- `void (*on_mouse_button)(void* data)`
- `void (*resize_callback)(void* data, ssize_t new_width, ssize_t new_height)`
- `void (*minimize_callback)(void* data)`
- `bool (*close_callback)(void* data)`
- `void (*custom_toolbar)(void* data, size_t width, size_t height)` (in `ZEN_WindowStyle`)
- `void (*win_proc_extension)(void* window, HWND hwnd, UINT uMsg, WPARAM wParam, LPARAM lParam)` (Windows only)
- `int (*create_command_pool)(ZEN_Window* window)`
- `int (*create_frame_buffer)(ZEN_Window* window)`
- `int (*create_render_pass)(ZEN_Window* window)`
- `int (*create_graphics_pipline)(ZEN_Window* window)`
- `void (*destroy_vk_pipeline)(ZEN_Window* window)`

---

## Core Functions

### Window Management
- `ZEN_Window* zen_create_window(const char* title, size_t width, size_t height, ZEN_RendererAPI api)`
- `bool zen_window_should_close(ZEN_Window* window)`
- `void zen_destroy_window(ZEN_Window* window)`

### Input Handling
- `bool zen_get_key_up(ZEN_Window* window, ZEN_KeyCode code)`
- `bool zen_get_key_down(ZEN_Window* window, ZEN_KeyCode code)`
- `bool zen_get_key_pressed(ZEN_Window* window, ZEN_KeyCode code)`
- `bool zen_get_mouse_up(ZEN_Window* window, size_t button)`
- `bool zen_get_mouse_down(ZEN_Window* window, size_t button)`
- `bool zen_get_mouse_pressed(ZEN_Window* window, size_t button)`

### Renderer Initialization
- `int zen_initialize_renderer(ZEN_Window* window, ZEN_RendererAPI api)`

### Windows-Specific Functions
- `LRESULT CALLBACK ZEN_WindowProcedure(HWND hwnd, UINT uMsg, WPARAM wParam, LPARAM lParam)`
- `void zen_update_key_states(ZEN_Window* window, UINT code, bool value)`
- `void zen_set_key_state(ZEN_Window* window, int index, bool value)`

### Vulkan Functions
- `void zen_set_vulkan_extensions(ZEN_VulkanInfo info)`
- `int zen_vk_device_has_extensions(VkPhysicalDevice device)`
- `int zen_vk_find_queue_families(ZEN_Window* window, VkPhysicalDevice device)`
- `size_t zen_vk_rate_physical_device(VkPhysicalDevice device)`
- `bool zen_vk_is_device_suitable(ZEN_Window* window, VkPhysicalDevice device)`
- `int zen_vk_query_swapchain_support(ZEN_Window* window, VkPhysicalDevice device)`
- `VkSurfaceFormatKHR zen_vk_choose_swap_surface_format(ZEN_Window* window)`
- `VkPresentModeKHR zen_vk_choose_swap_present_mode(ZEN_Window* window)`
- `VkExtent2D zen_vk_choose_swap_extent(ZEN_Window* window)`
- `int zen_vk_create_instance(uint32_t api_version)`
- `int zen_vk_create_surface(ZEN_Window* window)`
- `int zen_vk_pick_physical_device(ZEN_Window* window)`
- `int zen_vk_create_logical_device(void)`
- `int zen_vk_create_swapchain(ZEN_Window* window)`
- `int zen_vk_create_image_views(ZEN_Window* window)`
- `int zen_global_init_vulkan(ZEN_Window* window, uint32_t api_version)`

### Other Renderer Functions
- `int zen_global_init_directx(void)`
- `int zen_global_init_opengl(void)`

---

## Macros & Prefix Stripping
- Define `ZEN_STRIP_PREFIX` to use short names (e.g., `Window` instead of `ZEN_Window`).
- Define `ZEN_MAX_WINDOWS` to set the maximum number of windows (default: 10).
- `ZEN_VULKAN_VERSION` for Vulkan versioning.
- `ZEN_DEBUG` for debug logging.
- `debug_log(msg)` and `log_error(msg)` for logging.

---

## Example Usage
```c
ZEN_Window* window = zen_create_window("My App", 800, 600, ZEN_RAPI_OpenGL);
while (!zen_window_should_close(window)) {
    // Handle input, rendering, etc.
}
zen_destroy_window(window);
```

---

For more details, see the source code and comments in `zenlib_core.h`.
