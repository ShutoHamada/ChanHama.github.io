---
title: "Interactive Water"
date: 2025-12-01
tags: ["Unity", "Sensor", "Real-time"]
hero: "/images/interactive-water/hero.jpg"
---

## 概要
来場者の位置に反応して水面が変化するインタラクション。

## 役割
- Unity実装
- センサー入力処理
- 最適化（60fps維持）

## 技術
Unity / URP / OSC / Depth Camera

## 課題と解決
- 遅延 → タイムスタンプ同期 + フィルタ
- FPS低下 → GPU化 + バッチ最適化

## 結果
- 60fps（1080p）
- 入力〜表示の遅延：XXms
