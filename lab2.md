# Лабораторная работа №2 — Test Management (Qase)

## Цель работы
Ознакомиться с TMS и научиться работать с сущностями **test suite**, **test case**, **test plan**, **test run** на примере ранее созданных suite/case для ITMO EduTest.  
Выполнить unit-тесты и зафиксировать результат в **test run**.

## Используемая TMS
Qase.io (бесплатная версия).

## Часть 1. Знакомство с TMS (минимальные требования)
Требование: **≥ 1 test suite, ≥ 2 test case, 1 test plan, 1 test run**.

### 1) Test Suite и Test Cases (созданы ранее)
В Repository проекта присутствует как минимум один test suite и минимум два test case.

Скриншот Repository (видно suite и ≥2 cases):
![](images/2.png)

### 2) Создание Test Plan
Шаги:
1. Execution → Test Plans → Create plan
2. Название: `Lab 2 — Plan`
3. Add cases → выбрать минимум 2 test case из Repository
4. Save

Скриншот Test Plan с добавленными cases:
![](images/3.png)
![](images/4.png)
![](images/5.png)

### 3) Создание Test Run
Шаги:
1. Execution → Test Runs → Start new test run
2. Source: From a test plan → выбрать `Lab 2 — Plan`
3. Start run

Скриншот созданного Test Run:
![](images/6.png)

## Часть 2. Тестирование приложения по unit-тестам (Jest)

### 4) Запуск unit-тестов
Unit-тесты запускаются через Jest. Результат прогона фиксируется в отчёте.
```ts
import { isTestExpired, isTestNotStarted } from '@/lib/test-utils'

describe('Test Suite 1: Test Deadline Validation', () => {
  describe('isTestExpired', () => {
    it('TC-1.1: должен блокировать тест с прошедшим дедлайном', () => {
      const yesterday = new Date()
      yesterday.setDate(yesterday.getDate() - 1)

      const result = isTestExpired(yesterday.toISOString())

      expect(result).toBe(true)
    })

    it('TC-1.2: должен разрешать тест без дедлайна (null)', () => {
      const result = isTestExpired(null)

      expect(result).toBe(false)
    })

    it('TC-1.3: должен разрешать тест без дедлайна (undefined)', () => {
      const result = isTestExpired(undefined)

      expect(result).toBe(false)
    })

    it('TC-1.4: должен разрешать тест с будущим дедлайном', () => {
      const tomorrow = new Date()
      tomorrow.setDate(tomorrow.getDate() + 1)

      const result = isTestExpired(tomorrow.toISOString())

      expect(result).toBe(false)
    })

    it('TC-1.5: должен блокировать тест с дедлайном в прошлом относительно переданной даты', () => {
      const testDate = new Date('2024-01-01T12:00:00Z')
      const pastDeadline = '2023-12-31T12:00:00Z'

      const result = isTestExpired(pastDeadline, testDate)

      expect(result).toBe(true)
    })

    it('TC-1.6: должен разрешать тест когда дедлайн равен текущему времени (граничный случай)', () => {
      const now = new Date()
      const slightlyFuture = new Date(now.getTime() + 1000)

      const result = isTestExpired(slightlyFuture.toISOString(), now)

      expect(result).toBe(false)
    })

    it('TC-1.7: должен корректно обрабатывать дедлайн через месяц', () => {
      const nextMonth = new Date()
      nextMonth.setMonth(nextMonth.getMonth() + 1)

      const result = isTestExpired(nextMonth.toISOString())

      expect(result).toBe(false)
    })
  })

  describe('isTestNotStarted', () => {
    it('TC-1.8: должен блокировать тест, который еще не начался', () => {
      const tomorrow = new Date()
      tomorrow.setDate(tomorrow.getDate() + 1)

      const result = isTestNotStarted(tomorrow.toISOString())

      expect(result).toBe(true)
    })

    it('TC-1.9: должен разрешать тест без даты начала (null)', () => {
      const result = isTestNotStarted(null)

      expect(result).toBe(false)
    })

    it('TC-1.10: должен разрешать тест без даты начала (undefined)', () => {
      const result = isTestNotStarted(undefined)

      expect(result).toBe(false)
    })

    it('TC-1.11: должен разрешать тест с прошедшей датой начала', () => {
      const yesterday = new Date()
      yesterday.setDate(yesterday.getDate() - 1)

      const result = isTestNotStarted(yesterday.toISOString())

      expect(result).toBe(false)
    })

    it('TC-1.12: должен блокировать тест с датой начала в будущем относительно переданной даты', () => {
      const testDate = new Date('2024-01-01T12:00:00Z')
      const futureStart = '2024-01-02T12:00:00Z'

      const result = isTestNotStarted(futureStart, testDate)

      expect(result).toBe(true)
    })

    it('TC-1.13: должен разрешать тест когда дата начала равна текущему времени', () => {
      const now = new Date()
      const slightlyPast = new Date(now.getTime() - 1000)

      const result = isTestNotStarted(slightlyPast.toISOString(), now)

      expect(result).toBe(false)
    })

    it('TC-1.14: должен блокировать тест с датой начала через неделю', () => {
      const nextWeek = new Date()
      nextWeek.setDate(nextWeek.getDate() + 7)

      const result = isTestNotStarted(nextWeek.toISOString())

      expect(result).toBe(true)
    })
  })
})

```

Скриншот запуска unit-тестов (PASS):
![](images/7.png)

### 5) Завершение Test Run и фиксация результатов
В созданном Test Run выставлены статусы кейсов (например, Passed) в соответствии с результатами unit-тестов.

Скриншот Test Run со статусами (Passed/Failed) и прогрессом:
![](images/8.png)

## Вывод
Освоены сущности TMS (suite/case/plan/run), создан plan и run, выполнены unit-тесты и результаты отражены в test run.
