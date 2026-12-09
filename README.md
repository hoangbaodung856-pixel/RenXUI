# RenXUI

Thư viện giao diện (UI Library) hiện đại, tối ưu cho Roblox.

## Nạp thư viện

```lua
local renxui = loadstring(game:HttpGet("https://raw.githubusercontent.com/hoangbaodung856-pixel/RenXUI/refs/heads/main/RenXUI.lua"))()
```

## Khởi tạo nhanh

```lua
local Window = renxui:CreateWindow({
    Title = "RenXUI",
    SubTitle = "v11.0",
    Theme = "Aurora",
    MinimizeKey = Enum.KeyCode.RightShift,
})

local Tab = Window:AddTab({
    Title = "Main",
    Icon = "house",
})

local Section = Tab:AddSection("General")

Section:AddToggle("ExampleToggle", {
    Title = "Bật tính năng",
    Default = false,
    Callback = function(value)
        print("Toggle:", value)
    end,
})

Section:AddButton({
    Title = "Thông báo",
    Style = "Primary",
    Callback = function()
        renxui:Notify({
            Title = "RenXUI",
            Content = "Đã tải giao diện thành công!",
            Type = "Success",
            Duration = 4,
        })
    end,
})
```

## Themes hỗ trợ

`Aurora`, `Ember`, `Nebula`, `Matcha`, `Obsidian`, `Void`, `Sakura`, `Glacier`
