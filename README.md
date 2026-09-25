# CodeForge - منصة دروس خصوصية ذكية 🎓

منصة تعليمية متعددة الأنظمة تستخدم الذكاء الاصطناعي لتقديم دروس خصوصية شخصية للطلاب من المستوى التحضيري إلى الثانوي.

## ✨ المميزات الرئيسية

### 📚 المستويات التعليمية المدعومة
- **المستوى التحضيري** (Pre-school) - 3-6 سنوات
- **المستوى الابتدائي** (Primary) - 6-11 سنة
- **المستوى المتوسط** (Middle School) - 12-14 سنة
- **المستوى الثانوي** (Secondary) - 15-18 سنة

### 🤖 تقنيات الذكاء الاصطناعي
- معلم AI ذكي يتفاعل مع الطالب
- تحليل مستوى الطالب التلقائي
- إعطاء الدروس المخصصة حسب السرعة
- تقييم الأداء والتقدم
- توصيات تحسين مستمرة

### 📱 الأنظمة المدعومة
- 💻 **Web** (Windows, macOS, Linux)
- 📱 **Mobile** (iOS, Android)
- 📲 **Tablet** (iPad, Android Tablet)

### 👥 المستخدمون
- **الطلاب** - يتلقون الدروس
- **الآباء** - يراقبون التقدم
- **المعلمون** - يديرون المنصة
- **المسؤولون** - إدارة النظام

---

## 🏗️ البنية التقنية

```
SmartTutoring-Platform/
│
├── 📂 Backend (ASP.NET Core + C#)
│   ├── API Controllers
│   ├── Business Logic
│   ├── Database Models
│   ├── AI Services (OpenAI / Azure AI)
│   └── Authentication
│
├── 📂 Frontend (React.js)
│   ├── Student Dashboard
│   ├── Lesson Player
│   ├── Progress Tracking
│   └── Settings
│
├── 📂 Mobile (Flutter)
│   ├── iOS App
│   ├── Android App
│   └── Shared Code
│
└── 📂 Database (SQL Server / PostgreSQL)
    ├── Users
    ├── Lessons
    ├── Progress
    └── Analytics
```

---

## 🚀 التقنيات المستخدمة

| المكون | التقنية |
|-------|---------|
| **Backend** | ASP.NET Core 8.0 |
| **Language** | C# 12 |
| **Frontend Web** | React.js 18 |
| **Frontend Mobile** | Flutter |
| **Database** | SQL Server / PostgreSQL |
| **AI Service** | OpenAI GPT / Azure AI |
| **Authentication** | JWT / OAuth2 |
| **APIs** | RESTful API |

---

## 📖 المواد الدراسية المدعومة

### المستوى التحضيري
- 🔤 تعليم الأحرف والأرقام
- 🎨 الألوان والأشكال
- 🗣️ تنمية المهارات اللغوية

### المستوى الابتدائي
- 📖 اللغة العربية
- 🔢 الرياضيات
- 🌍 العلوم
- 🗺️ الجغرافيا
- 📚 الدراسات الاجتماعية

### المستوى المتوسط
- 📝 اللغة العربية المتقدمة
- 🧮 الرياضيات المتقدمة
- 🔬 العلوم (فيزياء، كيمياء، أحياء)
- 🗺️ الجغرافيا والجيولوجيا
- 📚 التاريخ والدراسات الاجتماعية
- 🎨 الفنون والتربية البدنية

### المستوى الثانوي
- 📚 اللغة العربية المتخصصة
- 🧮 الرياضيات المتقدمة
- ⚗️ الكيمياء والفيزياء والأحياء
- 💻 تقنية المعلومات
- 📖 التاريخ والجغرافيا المتقدمة

---

## 🔧 المميزات التقنية

### لوحة التحكم الذكية
```csharp
// مثال على معالجة درس بـ AI
public class AITutorService
{
    private readonly IOpenAIService _aiService;
    
    public async Task<LessonResponse> GenerateLesson(
        int studentId, 
        string subject, 
        int level)
    {
        var studentProfile = await GetStudentProfile(studentId);
        var customizedLesson = await _aiService
            .GeneratePersonalizedLesson(
                subject, 
                level, 
                studentProfile);
        
        return customizedLesson;
    }
}
```

### نظام التقييم الذكي
- تقييم تلقائي للإجابات
- معدل سرعة الفهم
- تحديد نقاط الضعف
- توصيات التحسين

### التتبع والتحليلات
- مراقبة التقدم اليومي
- تحليل الأداء
- توقعات المستوى المستقبلي
- تقارير للآباء

---

## 👨‍💻 الخطوات القادمة

### Phase 1: إعداد البنية الأساسية (أسبوع 1-2)
- [ ] إنشاء مشروع ASP.NET Core
- [ ] تصميم قاعدة البيانات
- [ ] إنشاء Controllers الأساسية
- [ ] تكامل مع OpenAI API

### Phase 2: تطوير Frontend (أسبوع 3-4)
- [ ] تصميم واجهة React
- [ ] صفحات الدرس والتقييم
- [ ] لوحة التحكم
- [ ] نظام المصادقة

### Phase 3: تطوير Mobile (أسبوع 5-6)
- [ ] تطبيق Flutter الأساسي
- [ ] دمج مع API الخلفية
- [ ] واجهة الدروس
- [ ] نظام الإشعارات

### Phase 4: الاختبار والنشر (أسبوع 7-8)
- [ ] اختبار شامل
- [ ] تحسينات الأداء
- [ ] النشر على الخوادم
- [ ] الدعم والصيانة

---

## 🎨 واجهات المستخدم الرئيسية

### 1. واجهة الطالب
- ✅ لوحة التحكم الرئيسية
- ✅ قائمة الدروس
- ✅ درس تفاعلي
- ✅ اختبارات وتقييمات
- ✅ إحصائيات التقدم

### 2. واجهة الوالد
- ✅ متابعة تقدم الطفل
- ✅ التقارير الأسبوعية
- ✅ التنبيهات والإشعارات
- ✅ الاتصال بالمعلم

### 3. واجهة المعلم
- ✅ إدارة الطلاب
- ✅ إنشاء دروس مخصصة
- ✅ تقييم الأداء
- ✅ رسائل للطلاب والآباء

### 4. لوحة الإدارة
- ✅ إحصائيات النظام
- ✅ إدارة المستخدمين
- ✅ إدارة المحتوى
- ✅ التحليلات المتقدمة

---

## 🔐 الأمان والخصوصية

- ✅ تشفير كامل البيانات
- ✅ مصادقة آمنة (JWT)
- ✅ حماية خصوصية الأطفال
- ✅ GDPR Compliance
- ✅ Backup آلي للبيانات

---

## 📊 الإحصائيات والتحليلات

```csharp
public class StudentAnalytics
{
    public int StudentId { get; set; }
    public float AverageScore { get; set; }
    public int LessonsCompleted { get; set; }
    public float ProgressRate { get; set; }
    public Dictionary<string, float> SubjectScores { get; set; }
    public List<string> WeakAreas { get; set; }
    public List<string> Recommendations { get; set; }
}
```

---

## 💰 نموذج الأسعار (مقترح)

- **الخطة المجانية**: دروس محدودة
- **الخطة الأساسية**: 29 دولار/شهر
- **الخطة المتقدمة**: 79 دولار/شهر
- **الخطة الاحترافية**: 149 دولار/شهر

---

## 🤝 المساهمة

نرحب بالمساهمات! يرجى:
1. Fork المشروع
2. Create branch جديد
3. Commit التغييرات
4. Push وإنشاء Pull Request

---

## 📞 التواصل والدعم

- 📧 البريد الإلكتروني: support@codeforge.com
- 💬 الدردشة الحية: في الموقع
- 📱 رقم الهاتف: +966 XXX XXX XXX

---

## 📄 الترخيص

هذا المشروع مرخص تحت MIT License

---

## 🙏 شكر خاص

شكر لجميع المساهمين والداعمين لهذا المشروع التعليمي الرائع!

**Made with ❤️ for Education**
