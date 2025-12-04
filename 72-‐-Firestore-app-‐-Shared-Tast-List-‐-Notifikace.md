# 7) Notifikace


## 7.1) Vytvoření Notification Channel 


V `MainActivity`:
```kotlin
private fun createNotificationChannel() {
    val channel = NotificationChannel(
        "tasks_channel",
        "Task Notifications",
        NotificationManager.IMPORTANCE_DEFAULT
    )

    val manager = getSystemService(NotificationManager::class.java)
    manager.createNotificationChannel(channel)
}
```

V `onCreate()` přidáme:

```kotlin
createNotificationChannel()
```


---

```xml

```

---

```xml

```