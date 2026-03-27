# Simplerjiang.AspnetCoreEmailSender

[![NuGet](https://img.shields.io/nuget/v/Simplerjiang.AspnetCoreEmailSender)](https://www.nuget.org/packages/Simplerjiang.AspnetCoreEmailSender/)
[![Downloads](https://img.shields.io/nuget/dt/Simplerjiang.AspnetCoreEmailSender)](https://www.nuget.org/packages/Simplerjiang.AspnetCoreEmailSender/)

一个面向 **ASP.NET Core** 的 SMTP 邮件发送组件，适合用于：

- 用户注册通知
- 验证码 / 邮件确认
- 系统提醒
- 业务通知邮件

English summary: an SMTP email sender component for ASP.NET Core, built around dependency injection and configuration binding.

## Package

NuGet: <https://www.nuget.org/packages/Simplerjiang.AspnetCoreEmailSender/>

## 当前实现概览

根据源码，组件的核心由两部分构成：

- `EmailSender`：实现 `Microsoft.AspNetCore.Identity.UI.Services.IEmailSender`
- `EmailSettings`：用于 SMTP 配置绑定

底层发送依赖：

- `MailKit`
- `MimeKit`

目标框架：`netcoreapp2.2`

## 支持的使用方式

### 1. 直接传入配置对象

```csharp
services.AddScoped<IEmailSender>(_ =>
{
    var settings = new EmailSettings
    {
        MailServer = "smtp.qq.com",
        UseSSH = true,
        MailPort = 465,
        Sender = "your-account@example.com",
        SenderName = "System Mailer",
        Password = "your-password",
        ToNickName = "Receiver"
    };

    return new EmailSender(settings);
});
```

### 2. 通过 `IOptions<EmailSettings>` 绑定配置

```csharp
services.Configure<EmailSettings>(Configuration.GetSection("EmailSettings"));
services.AddScoped<IEmailSender, EmailSender>();
```

对应的 `appsettings.json` 示例：

```json
{
  "EmailSettings": {
    "MailServer": "smtp.qq.com",
    "MailPort": 465,
    "UseSSH": true,
    "SenderName": "System Mailer",
    "Sender": "your-account@example.com",
    "Password": "your-password",
    "ToNickName": "Receiver"
  }
}
```

## 控制器中使用

```csharp
using Microsoft.AspNetCore.Identity.UI.Services;

public class HomeController : Controller
{
    private readonly IEmailSender _sender;

    public HomeController(IEmailSender sender)
    {
        _sender = sender;
    }

    public async Task<IActionResult> Test()
    {
        await _sender.SendEmailAsync(
            "receiver@example.com",
            "Subject",
            "<strong>Hello from ASP.NET Core</strong>");

        return Ok();
    }
}
```

## EmailSettings 字段

当前配置对象包含以下字段：

- `MailServer`
- `MailPort`
- `UseSSH`
- `SenderName`
- `Sender`
- `Password`
- `ToNickName`

## 适合谁

如果你想快速在 ASP.NET Core 项目里接上 SMTP 邮件能力，并且更偏好：

- 依赖注入友好的写法
- 比较轻量的封装
- 直接可读的配置结构

那么这个组件是一个不错的起点。

## Source

核心实现文件：

- `Simplerjiang.AspnetCoreEmailSender/EmailSender.cs`
- `Simplerjiang.AspnetCoreEmailSender/EmailSettings.cs`

如果你有改进建议，欢迎提 Issue 或 PR。