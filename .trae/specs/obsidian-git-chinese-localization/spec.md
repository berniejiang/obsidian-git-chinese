# Obsidian Git 插件汉化 - Product Requirement Document

## Overview
- **Summary**: 将 Obsidian Git 插件的所有用户界面文本汉化为简体中文，包括命令名称、设置选项、模态框提示、通知消息、状态栏信息等。
- **Purpose**: 为中文用户提供更好的本地化体验，使他们能够更方便地理解和使用 Git 插件的各项功能。
- **Target Users**: 使用 Obsidian Git 插件的中文用户

## Goals
- 汉化所有插件命令名称
- 汉化所有设置项的名称和描述
- 汉化所有模态框的标题、提示文本和按钮
- 汉化所有通知消息
- 汉化所有 Svelte 组件中的用户界面文本
- 保持插件原有功能不变
- 确保汉化后的文本符合中文用户的使用习惯

## Non-Goals (Out of Scope)
- 修改插件的功能逻辑
- 支持多种语言切换（仅汉化英文→简体中文）
- 汉化代码注释
- 汉化技术文档（如 README 等）

## Background & Context
- 这是一个 Obsidian Git 插件版本 2.38.0 的本地化项目
- 项目使用 TypeScript + Svelte 开发
- 所有 UI 文本目前均以硬编码英文形式存在于各个源文件中
- 没有现有的国际化框架，需要直接替换源文件中的英文文本

## Functional Requirements
- **FR-1**: 汉化 src/commands.ts 中的所有命令名称
- **FR-2**: 汉化 src/setting/settings.ts 中的所有设置项和描述
- **FR-3**: 汉化 src/ui/modals/ 目录下的所有模态框文本
- **FR-4**: 汉化 src/main.ts 中的所有通知和提示文本
- **FR-5**: 汉化所有 Svelte 组件（*.svelte）中的 UI 文本
- **FR-6**: 汉化其他相关文件中的用户可见文本

## Non-Functional Requirements
- **NFR-1**: 保持原有代码结构和功能逻辑完全不变
- **NFR-2**: 汉化后的文本应当自然流畅，符合中文用户的使用习惯
- **NFR-3**: 保持 Git 相关术语的一致性（如 commit、push、pull、branch 等）
- **NFR-4**: 项目能够正常编译通过

## Constraints
- **Technical**: TypeScript + Svelte 项目，需要保持代码可编译性
- **Business**: 仅进行中文本地化，不添加新功能
- **Dependencies**: 无外部依赖需要修改

## Assumptions
- 插件现有的英文文本都是用户可见的
- 汉化仅需要替换硬编码的字符串
- 没有动态生成的英文文本需要处理
- Git 术语保持英文（如 commit、push、pull），或者使用中文翻译（提交、推送、拉取）保持一致性

## Acceptance Criteria

### AC-1: 命令名称汉化完成
- **Given**: 插件已正确安装
- **When**: 用户打开命令面板
- **Then**: 所有 Git 相关命令的名称显示为中文
- **Verification**: `programmatic`
- **Notes**: 验证 commands.ts 中的所有命令 name 属性已被汉化

### AC-2: 设置界面汉化完成
- **Given**: 用户打开插件设置页面
- **When**: 用户浏览所有设置选项
- **Then**: 所有设置项的名称、描述和选项都显示为中文
- **Verification**: `human-judgment`
- **Notes**: 需要人工验证设置页面的完整汉译效果

### AC-3: 模态框汉化完成
- **Given**: 用户触发各种模态框操作
- **When**: 模态框弹出
- **Then**: 模态框的标题、提示文本和按钮都显示为中文
- **Verification**: `human-judgment`
- **Notes**: 包括 discardModal、generalModal、branchModal 等所有模态框

### AC-4: 通知消息汉化完成
- **Given**: 用户执行各种 Git 操作
- **When**: 系统显示通知消息
- **Then**: 所有通知消息显示为中文
- **Verification**: `programmatic`
- **Notes**: 验证 main.ts 等文件中的 Notice 和 displayMessage 调用

### AC-5: 项目正常编译
- **Given**: 所有汉化修改已完成
- **When**: 运行构建命令
- **Then**: 项目编译成功，无错误
- **Verification**: `programmatic`
- **Notes**: 运行 pnpm run build 验证

## Open Questions
- [ ] Git 术语的翻译策略：是全部保留英文（commit、push）还是全部汉化（提交、推送），或者混合使用？
- [ ] 是否需要保留某些技术术语的英文原词以保持专业性？
