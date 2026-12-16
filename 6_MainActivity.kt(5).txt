@file:OptIn(androidx.compose.material3.ExperimentalMaterial3Api::class)

package com.example.sciencefeed

import android.content.Context
import android.content.Intent
import android.content.SharedPreferences
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.BackHandler
import androidx.activity.compose.setContent
import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.horizontalScroll
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardActions
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.platform.LocalUriHandler
import androidx.compose.ui.text.AnnotatedString
import androidx.compose.ui.text.SpanStyle
import androidx.compose.ui.text.buildAnnotatedString
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.ImeAction
import androidx.compose.ui.text.input.KeyboardType
import kotlin.math.PI
import kotlin.math.abs
import kotlin.math.acos
import kotlin.math.sqrt
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.text.withStyle
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.core.text.HtmlCompat
import coil.compose.AsyncImage
import com.google.mediapipe.tasks.genai.llminference.LlmInference
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.async
import kotlinx.coroutines.awaitAll
import kotlinx.coroutines.coroutineScope
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import kotlinx.coroutines.withContext
import org.json.JSONObject
import org.xmlpull.v1.XmlPullParser
import java.io.File
import java.io.FileOutputStream
import java.io.IOException
import java.io.StringReader
import java.net.HttpURLConnection
import java.net.URL
import java.net.URLEncoder
import java.text.SimpleDateFormat
import java.util.Calendar
import java.util.Date
import java.util.Locale

// ---------- Оформление ----------
val Ink = Color(0xFF1A1A1A)
val Paper = Color(0xFFF6F6F3)
val Rule = Color(0xFFD9D9D3)
val Navy = Color(0xFF1F2A44)
val Muted = Color(0xFF5E5E58)
val Mark = Color(0xFFFFF0B3)

const val WIKI = "Википедия"
const val ALL = "Все источники"
const val UA_API = "ScienceFeed/1.0 (Android learning app)"
const val UA_WEB = "Mozilla/5.0 (Linux; Android 13; Mobile) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Mobile Safari/537.36"

// ---------- Данные ----------
data class Article(
    val id: Long, val title: String, val text: String, val image: String?, val topic: String,
    val source: String = WIKI, val url: String? = null, val body: String? = null, val date: Long = 0L
)
data class Cat(val color: Color, val queries: List<String>)
data class Blk(val level: Int, val text: String, val img: String? = null) // level: 0 абзац, 2-3 заголовок, -1 картинка
data class Feed(val name: String, val url: String)

val FEEDS = listOf(
    Feed("N+1", "https://nplus1.ru/rss"),
    Feed("Naked Science", "https://naked-science.ru/feed"),
    Feed("Наука и жизнь", "https://www.nkj.ru/rss/")
)
val SOURCES = listOf(ALL, WIKI) + FEEDS.map { it.name }

val CATS = linkedMapOf(
    "Философия" to Cat(Color(0xFF5B3F8C), listOf("философия", "этика философия", "стоицизм", "экзистенциализм")),
    "Математика" to Cat(Color(0xFF1B5FA8), listOf("математика", "теория чисел", "математическая логика", "теория вероятностей")),
    "Алгебра" to Cat(Color(0xFF0D47A1), listOf("алгебра", "уравнения", "функции математика")),
    "Геометрия" to Cat(Color(0xFF006064), listOf("геометрия", "планиметрия", "стереометрия")),
    "Эмоции" to Cat(Color(0xFF9A6200), listOf("эмоции", "психология эмоции", "когнитивные искажения", "эмоциональный интеллект")),
    "Физика" to Cat(Color(0xFF00695C), listOf("физика", "квантовая механика", "теория относительности", "термодинамика")),
    "Биология" to Cat(Color(0xFF2E6B31), listOf("биология", "эволюция", "генетика", "микробиология")),
    "Медицина" to Cat(Color(0xFFB3261E), listOf("медицина", "физиология человека", "иммунология", "фармакология")),
    "Космос" to Cat(Color(0xFF2F3B8C), listOf("астрономия", "космос", "экзопланеты", "чёрные дыры")),
    "Экономика" to Cat(Color(0xFF5D4037), listOf("экономика", "поведенческая экономика", "финансы")),
    "Мозг" to Cat(Color(0xFF9C1A4F), listOf("нейронаука", "память психология", "сон мозг", "когнитивная психология")),
    "Химия" to Cat(Color(0xFF7B1FA2), listOf("химия", "органическая химия", "химические элементы")),
    "История науки" to Cat(Color(0xFF455A64), listOf("история науки", "великие учёные", "научные открытия")),
    "Языки" to Cat(Color(0xFFB45309), listOf("лингвистика", "языки мира", "этимология")),
    "Наука" to Cat(Color(0xFF37474F), listOf("наука", "научное открытие", "технологии будущего"))
)

val TOPIC_RULES = listOf(
    "Космос" to Regex("космос|космич|астроном|планет|галактик|звезд|звёзд|марс|луна|лунн|телескоп|комет|орбит"),
    "Мозг" to Regex("мозг|нейро|памят|когнитив|нейрон"),
    "Медицина" to Regex("медицин|болезн|вакцин|лекарств|здоровь|вирус|инфекц|терапи|иммун|онколог|пациент"),
    "Физика" to Regex("физик|квант|частиц|лазер|излучен|магнит|атом|ядерн|гравитац|сверхпровод"),
    "Химия" to Regex("хими|молекул|реакци|полимер|катализ|кислот"),
    "Биология" to Regex("биолог|геном|генетик|клетк|эволюц|животн|растен|бактер|днк|зоолог|мыш|птиц|рыб"),
    "Математика" to Regex("математик|теорем|доказат|алгоритм"),
    "Философия" to Regex("философ|этик|сознани"),
    "Эмоции" to Regex("эмоци|психолог|стресс|тревож|настроени"),
    "Экономика" to Regex("эконом|рынок|финанс|инфляц"),
    "История науки" to Regex("археолог|древн|раскоп|мумии|палеонт|средневеков"),
    "Языки" to Regex("язык|лингвист|диалект")
)

fun guessTopic(s: String): String {
    val l = s.lowercase()
    return TOPIC_RULES.firstOrNull { it.second.containsMatchIn(l) }?.first ?: "Наука"
}

// ---------- Сеть ----------
fun httpGet(url: String, ua: String = UA_API): String {
    val c = URL(url).openConnection() as HttpURLConnection
    c.setRequestProperty("User-Agent", ua)
    c.setRequestProperty("Accept-Language", "ru")
    c.connectTimeout = 10000
    c.readTimeout = 15000
    return c.inputStream.bufferedReader().use { it.readText() }
}

// ---------- Разбор текста ----------
fun plain(html: String): String =
    HtmlCompat.fromHtml(html, HtmlCompat.FROM_HTML_MODE_COMPACT).toString()
        .replace('\uFFFC', ' ').replace(Regex("\\s+"), " ").trim()

fun sentences(p: String): List<String> =
    p.split(Regex("(?<=[.!?…])\\s+(?=[А-ЯЁA-Z«\"])")).filter { it.isNotBlank() }

// ---------- Формулы из Википедии: TeX в читаемый вид ----------
val TEX_MAP = listOf(
    "\\left" to "", "\\right" to "", "\\leq" to "≤", "\\le" to "≤", "\\geq" to "≥", "\\ge" to "≥",
    "\\neq" to "≠", "\\ne" to "≠", "\\approx" to "≈", "\\infty" to "∞", "\\int" to "∫", "\\cdot" to "·",
    "\\times" to "×", "\\pm" to "±", "\\pi" to "π", "\\alpha" to "α", "\\beta" to "β", "\\gamma" to "γ",
    "\\varphi" to "φ", "\\angle" to "∠", "\\triangle" to "△", "\\perp" to "⊥", "\\parallel" to "∥",
    "\\Rightarrow" to "⇒", "\\to" to "→", "\\in" to "∈", "\\sum" to "Σ", "\\operatorname" to "",
    "\\mathrm" to "", "\\text" to "", "\\," to " ", "\\;" to " ", "\\ " to " ", "\\!" to ""
)

fun texToText(t: String): String {
    var s = t.trim()
    val frac = Regex("\\\\[dt]?frac\\s*\\{([^{}]*)\\}\\s*\\{([^{}]*)\\}")
    repeat(3) { s = frac.replace(s) { "(" + it.groupValues[1] + ")/(" + it.groupValues[2] + ")" } }
    s = Regex("\\\\sqrt\\s*\\{([^{}]*)\\}").replace(s) { "√(" + it.groupValues[1] + ")" }
    for ((k, v) in TEX_MAP) s = s.replace(k, v)
    s = s.replace("^{2}", "²").replace("^{3}", "³").replace("^2", "²").replace("^3", "³")
    s = Regex("\\^\\{([^{}]*)\\}").replace(s) { "^(" + it.groupValues[1] + ")" }
    s = Regex("_\\{([^{}]*)\\}").replace(s) { "_" + it.groupValues[1] }
    s = s.replace("{", "").replace("}", "").replace("\\", "")
    return s.replace(Regex("\\s+"), " ").trim()
}

fun cleanTex(raw: String): String {
    val key = "{\\displaystyle"
    if (!raw.contains(key)) return raw
    val sb = StringBuilder()
    var i = 0
    while (i < raw.length) {
        if (raw.startsWith(key, i)) {
            var depth = 0
            var j = i
            while (j < raw.length) {
                if (raw[j] == '{') depth++ else if (raw[j] == '}') { depth--; if (depth == 0) break }
                j++
            }
            sb.append(texToText(raw.substring(i + key.length, minOf(j, raw.length))))
            i = j + 1
        } else { sb.append(raw[i]); i++ }
    }
    return sb.toString()
}

// ---------- Алгебра и геометрия ----------
data class MathTopic(val group: String, val title: String, val query: String)

val MATH = listOf(
    MathTopic("Алгебра", "Линейные уравнения", "линейное уравнение"),
    MathTopic("Алгебра", "Квадратные уравнения", "квадратное уравнение"),
    MathTopic("Алгебра", "Теорема Виета", "теорема Виета"),
    MathTopic("Алгебра", "Системы уравнений", "система линейных алгебраических уравнений"),
    MathTopic("Алгебра", "Неравенства", "неравенство математика"),
    MathTopic("Алгебра", "Функции и графики", "график функции"),
    MathTopic("Алгебра", "Степени и корни", "степень числа"),
    MathTopic("Алгебра", "Логарифмы", "логарифм"),
    MathTopic("Алгебра", "Арифметическая прогрессия", "арифметическая прогрессия"),
    MathTopic("Алгебра", "Геометрическая прогрессия", "геометрическая прогрессия"),
    MathTopic("Алгебра", "Многочлены", "многочлен"),
    MathTopic("Алгебра", "Тригонометрия", "тригонометрические функции"),
    MathTopic("Алгебра", "Производная", "производная функции"),
    MathTopic("Алгебра", "Комплексные числа", "комплексное число"),
    MathTopic("Геометрия", "Теорема Пифагора", "теорема Пифагора"),
    MathTopic("Геометрия", "Треугольники", "треугольник"),
    MathTopic("Геометрия", "Подобие треугольников", "подобие треугольников"),
    MathTopic("Геометрия", "Теорема синусов", "теорема синусов"),
    MathTopic("Геометрия", "Теорема косинусов", "теорема косинусов"),
    MathTopic("Геометрия", "Окружность", "окружность"),
    MathTopic("Геометрия", "Четырёхугольники", "четырёхугольник"),
    MathTopic("Геометрия", "Площадь фигур", "площадь геометрической фигуры"),
    MathTopic("Геометрия", "Векторы", "вектор геометрия"),
    MathTopic("Геометрия", "Метод координат", "декартова система координат"),
    MathTopic("Геометрия", "Многогранники", "многогранник"),
    MathTopic("Геометрия", "Объём тел", "объём")
)
val MATH_GROUPS = MATH.groupBy { it.group }

// ---------- Точные калькуляторы (без ИИ) ----------
fun num(s: String): Double? = s.trim().replace(',', '.').toDoubleOrNull()

fun fmt(x: Double): String {
    val r = Math.rint(x)
    return if (abs(x - r) < 1e-9 && abs(x) < 1e12) r.toLong().toString()
    else String.format(Locale.US, "%.4f", x).trimEnd('0').trimEnd('.')
}

fun solveQuad(a: Double, b: Double, c: Double): String {
    if (a == 0.0) return if (b == 0.0) (if (c == 0.0) "Любое x подходит" else "Решений нет")
        else "Это линейное уравнение: x = −c/b = " + fmt(-c / b)
    val d = b * b - 4 * a * c
    val sb = StringBuilder("D = b² − 4ac = " + fmt(d) + "\n")
    if (abs(d) < 1e-12) {
        sb.append("D = 0: один корень\nx = −b/2a = " + fmt(-b / (2 * a)))
    } else if (d > 0) {
        val s = sqrt(d)
        val x1 = (-b - s) / (2 * a)
        val x2 = (-b + s) / (2 * a)
        sb.append("D > 0: два корня\nx₁ = (−b − √D)/2a = " + fmt(x1) + "\nx₂ = (−b + √D)/2a = " + fmt(x2))
        sb.append("\nПроверка по Виету: x₁ + x₂ = " + fmt(x1 + x2) + " (−b/a = " + fmt(-b / a) + "), x₁·x₂ = " + fmt(x1 * x2) + " (c/a = " + fmt(c / a) + ")")
    } else {
        sb.append("D < 0: действительных корней нет.\nКомплексные: x = " + fmt(-b / (2 * a)) + " ± " + fmt(sqrt(-d) / (2 * abs(a))) + "i")
    }
    return sb.toString()
}

fun solvePyth(a: Double?, b: Double?, c: Double?): String {
    if (listOfNotNull(a, b, c).size != 2) return "Заполните ровно два поля из трёх: катеты a, b и гипотенуза c."
    if (c == null) return "c = √(a² + b²) = √" + fmt(a!! * a + b!! * b) + " = " + fmt(sqrt(a * a + b * b))
    if (a == null) {
        if (c <= b!!) return "Гипотенуза должна быть больше катета."
        return "a = √(c² − b²) = √" + fmt(c * c - b * b) + " = " + fmt(sqrt(c * c - b * b))
    }
    if (c <= a) return "Гипотенуза должна быть больше катета."
    return "b = √(c² − a²) = √" + fmt(c * c - a * a) + " = " + fmt(sqrt(c * c - a * a))
}

fun solveTri(a: Double, b: Double, c: Double): String {
    if (a <= 0 || b <= 0 || c <= 0 || a + b <= c || a + c <= b || b + c <= a)
        return "Такого треугольника нет: сумма любых двух сторон должна быть больше третьей."
    val p = (a + b + c) / 2
    val s = sqrt(p * (p - a) * (p - b) * (p - c))
    fun ang(x: Double, y: Double, z: Double) = acos(((y * y + z * z - x * x) / (2 * y * z)).coerceIn(-1.0, 1.0)) * 180 / PI
    val sides = listOf(a, b, c).sorted()
    val q = sides[0] * sides[0] + sides[1] * sides[1] - sides[2] * sides[2]
    val kind = (if (abs(q) < 1e-9) "прямоугольный" else if (q < 0) "тупоугольный" else "остроугольный") +
        (if (abs(a - b) < 1e-9 && abs(b - c) < 1e-9) ", равносторонний" else if (abs(a - b) < 1e-9 || abs(b - c) < 1e-9 || abs(a - c) < 1e-9) ", равнобедренный" else "")
    return "Вид: " + kind + "\nПериметр P = " + fmt(2 * p) + ", полупериметр p = " + fmt(p) +
        "\nПлощадь по Герону S = √(p(p−a)(p−b)(p−c)) = " + fmt(s) +
        "\nУглы (теорема косинусов): A = " + fmt(ang(a, b, c)) + "°, B = " + fmt(ang(b, a, c)) + "°, C = " + fmt(ang(c, a, b)) + "°" +
        "\nВысота к стороне a: h = 2S/a = " + fmt(2 * s / a) +
        "\nРадиус вписанной окружности r = S/p = " + fmt(s / p) +
        "\nРадиус описанной окружности R = abc/(4S) = " + fmt(a * b * c / (4 * s))
}

val KEY = listOf("впервые", "главн", "основн", "важн", "открыт", "доказ", "показал", "результат", "вывод", "причин", "определя")

fun score(s: String): Int {
    val l = s.lowercase()
    var sc = 0
    if (l.contains("— это") || l.contains("называется") || l.contains("является") || l.contains("представляет собой")) sc += 2
    if (s.any { it.isDigit() }) sc += 1
    if (KEY.any { l.contains(it) }) sc += 1
    if (s.length in 60..230) sc += 1 else if (s.length < 40 || s.length > 320) sc -= 2
    return sc
}

fun highlighted(p: String): AnnotatedString {
    val ss = sentences(p)
    if (ss.size < 2) return AnnotatedString(p)
    val best = ss.withIndex().maxByOrNull { score(it.value) } ?: return AnnotatedString(p)
    if (score(best.value) < 3) return AnnotatedString(p)
    return buildAnnotatedString {
        ss.forEachIndexed { i, s ->
            if (i == best.index) withStyle(SpanStyle(background = Mark, fontWeight = FontWeight.Medium)) { append(s) } else append(s)
            if (i < ss.size - 1) append(" ")
        }
    }
}

// Выжимка для ИИ: начало статьи + самые «содержательные» предложения
fun digest(blocks: List<Blk>, fallback: String, limit: Int = 1500): String {
    val paras = blocks.filter { it.level == 0 }.map { it.text }
    if (paras.isEmpty()) return fallback.take(limit)
    val head = paras.first().take(600)
    val rest = paras.drop(1).flatMap { sentences(it) }
    val picked = rest.withIndex().sortedByDescending { score(it.value) }.take(8)
        .sortedBy { it.index }.joinToString(" ") { it.value }
    return (head + "\n" + picked).take(limit)
}

val JUNK = Regex("(?is)<(script|style|nav|footer|aside|form|noscript|svg)[^>]*>.*?</\\1>")
val BLOCK = Regex("(?is)(<img[^>]*>)|<(h[1-4])[^>]*>(.*?)</\\2>|<(p|li|blockquote)[^>]*>(.*?)</\\4>")
val ATTR_DATA = Regex("(?is)data-(?:src|original)=[\"']([^\"']+)[\"']")
val ATTR_SRC = Regex("(?is)\\ssrc=[\"']([^\"']+)[\"']")
val IMG_BAD = Regex("(?i)logo|icon|avatar|sprite|emoji|pixel|counter|1x1|banner|\\.gif|\\.svg|share|button")
val IMG_RE = Regex("(?is)<img[^>]*?src=[\"']([^\"']+)[\"']")

fun htmlBlocks(html0: String, base: String): List<Blk> {
    val html = JUNK.replace(html0, "")
    val out = mutableListOf<Blk>()
    for (m in BLOCK.findAll(html)) {
        val tag = m.groups[1]?.value
        if (tag != null) {
            val raw = (ATTR_DATA.find(tag) ?: ATTR_SRC.find(tag))?.groupValues?.get(1) ?: continue
            val u = runCatching { URL(URL(base), raw.trim()).toString() }.getOrNull() ?: continue
            if (u.startsWith("http") && !IMG_BAD.containsMatchIn(u)) out.add(Blk(-1, "", u))
            continue
        }
        val h = m.groups[2]?.value
        if (h != null) {
            val t = plain(m.groups[3]?.value ?: "")
            if (t.isNotEmpty()) out.add(Blk(if (h.lowercase() == "h2") 2 else 3, t))
            continue
        }
        val t = plain(m.groups[5]?.value ?: "")
        if (t.length > 25) out.add(Blk(0, t))
    }
    return out
}

// ---------- Википедия ----------
suspend fun fetchPage(query: String, offset: Int): List<Article> = withContext(Dispatchers.IO) {
    val body = httpGet("https://ru.wikipedia.org/w/api.php?action=query&format=json&generator=search" +
        "&gsrsearch=${URLEncoder.encode(query, "UTF-8")}&gsrlimit=10&gsroffset=$offset" +
        "&prop=extracts%7Cpageimages&exintro=1&explaintext=1&exsentences=4" +
        "&piprop=thumbnail&pithumbsize=700")
    val pages = JSONObject(body).optJSONObject("query")?.optJSONObject("pages")
        ?: return@withContext emptyList()
    pages.keys().asSequence().map { pages.getJSONObject(it) }
        .sortedBy { it.optInt("index") }
        .mapNotNull { p ->
            val t = cleanTex(p.optString("extract")).trim()
            if (t.length < 80) null
            else Article(p.getLong("pageid"), p.getString("title"), t,
                p.optJSONObject("thumbnail")?.optString("source"), query)
        }.toList()
}

suspend fun fetchFull(id: Long): List<Blk> = withContext(Dispatchers.IO) {
    val body = httpGet("https://ru.wikipedia.org/w/api.php?action=query&format=json" +
        "&prop=extracts&explaintext=1&pageids=$id")
    val raw = cleanTex(JSONObject(body).getJSONObject("query").getJSONObject("pages")
        .getJSONObject(id.toString()).optString("extract"))
    val stop = setOf("Примечания", "Литература", "Ссылки", "См. также", "Источники", "Комментарии")
    val head = Regex("^(=+)\\s*(.*?)\\s*=+$")
    val out = mutableListOf<Blk>()
    var skip = false
    for (line in raw.lines()) {
        val l = line.trim()
        if (l.isEmpty()) continue
        val m = head.find(l)
        if (m != null) {
            val t = m.groupValues[2]
            skip = t in stop
            if (!skip) out.add(Blk(m.groupValues[1].length, t))
        } else if (!skip) out.add(Blk(0, l))
    }
    out
}

suspend fun fetchWikiImages(id: Long): List<String> = withContext(Dispatchers.IO) {
    val body = httpGet("https://ru.wikipedia.org/w/api.php?action=query&format=json&generator=images" +
        "&pageids=$id&gimlimit=30&prop=imageinfo&iiprop=url%7Cmime&iiurlwidth=800")
    val pages = JSONObject(body).optJSONObject("query")?.optJSONObject("pages")
        ?: return@withContext emptyList()
    val bad = Regex("(?i)flag_of|logo|icon|symbol|ambox|edit-|question_book|portal|commons-|folder|nuvola|arrow|map_marker|blank|pictogram|wikiquote|wikisource|wiktionary|disambig")
    pages.keys().asSequence().map { pages.getJSONObject(it) }
        .filter { !bad.containsMatchIn(it.optString("title")) }
        .mapNotNull { p ->
            val ii = p.optJSONArray("imageinfo")?.optJSONObject(0) ?: return@mapNotNull null
            val mime = ii.optString("mime")
            if (mime != "image/jpeg" && mime != "image/png") null else ii.optString("thumburl").ifEmpty { null }
        }.distinct().take(6).toList()
}

fun withImages(blocks: List<Blk>, imgs: List<String>): List<Blk> {
    if (imgs.isEmpty()) return blocks
    val out = mutableListOf<Blk>()
    var k = 0
    var par = 0
    for (b in blocks) {
        out.add(b)
        if (b.level == 0) {
            par++
            if (par % 4 == 3 && k < imgs.size) { out.add(Blk(-1, "", imgs[k])); k++ }
        }
    }
    return out
}

// ---------- Другие источники (RSS) ----------
fun parseDate(s: String): Long = runCatching {
    SimpleDateFormat("EEE, dd MMM yyyy HH:mm:ss Z", Locale.US).parse(s.trim())!!.time
}.getOrDefault(0L)

suspend fun fetchFeed(f: Feed): List<Article> = withContext(Dispatchers.IO) {
    val xml = httpGet(f.url, UA_WEB)
    val p = android.util.Xml.newPullParser()
    p.setInput(StringReader(xml))
    val out = mutableListOf<Article>()
    var inItem = false
    var title = ""
    var link = ""
    var desc = ""
    var content = ""
    var enc: String? = null
    var date = ""
    val cats = mutableListOf<String>()
    val imgExt = Regex("(?i).*\\.(jpe?g|png|webp)(\\?.*)?$")
    var ev = p.eventType
    while (ev != XmlPullParser.END_DOCUMENT) {
        if (ev == XmlPullParser.START_TAG) {
            val n = p.name
            if (n == "item") {
                inItem = true; title = ""; link = ""; desc = ""; content = ""; enc = null; date = ""; cats.clear()
            } else if (inItem) {
                when (n) {
                    "title" -> title = p.nextText()
                    "link" -> link = p.nextText()
                    "description" -> desc = p.nextText()
                    "content:encoded" -> content = p.nextText()
                    "pubDate" -> date = p.nextText()
                    "category" -> cats.add(p.nextText())
                    "enclosure", "media:content" -> {
                        val u = p.getAttributeValue(null, "url")
                        val t = p.getAttributeValue(null, "type") ?: ""
                        if (u != null && enc == null && (t.startsWith("image") || imgExt.matches(u))) enc = u
                    }
                }
            }
        } else if (ev == XmlPullParser.END_TAG && p.name == "item" && inItem) {
            inItem = false
            val promo = cats.any { it.lowercase().contains("партн") || it.lowercase().contains("реклам") }
            val src = plain(if (desc.isNotBlank()) desc else content)
            val summary = sentences(src).take(4).joinToString(" ").take(420)
            if (!promo && title.isNotBlank() && link.isNotBlank() && summary.length >= 40) {
                val img = enc ?: IMG_RE.find(content)?.groupValues?.get(1) ?: IMG_RE.find(desc)?.groupValues?.get(1)
                out.add(Article(
                    id = -(link.hashCode().toLong() and 0x7fffffffL) - 1,
                    title = plain(title), text = summary, image = img,
                    topic = guessTopic(title + " " + cats.joinToString(" ") + " " + summary),
                    source = f.name, url = link.trim(),
                    body = if (content.length > 1500) content else null,
                    date = parseDate(date)
                ))
            }
        }
        ev = p.next()
    }
    out
}

suspend fun loadRss(): List<Article> = coroutineScope {
    FEEDS.map { f -> async(Dispatchers.IO) { runCatching { fetchFeed(f).take(25) }.getOrDefault(emptyList()) } }
        .awaitAll().flatten().sortedByDescending { it.date }
}

suspend fun fetchPageBlocks(url: String): List<Blk> = withContext(Dispatchers.IO) {
    val html = httpGet(url, UA_WEB)
    val art = Regex("(?is)<article[^>]*>(.*?)</article>").findAll(html).map { it.groupValues[1] }.maxByOrNull { it.length }
    val a = if (art != null) htmlBlocks(art, url) else emptyList()
    if (a.count { it.level == 0 } >= 3) a else htmlBlocks(html, url)
}

// Полный текст статьи из любого источника
suspend fun loadBody(a: Article): List<Blk> = withContext(Dispatchers.IO) {
    if (a.source == WIKI) {
        val text = fetchFull(a.id)
        val imgs = runCatching { fetchWikiImages(a.id) }.getOrDefault(emptyList())
        return@withContext withImages(text, imgs)
    }
    val fromBody = a.body?.let { htmlBlocks(it, a.url ?: "") } ?: emptyList()
    val blocks = if (fromBody.count { it.level == 0 } >= 3) fromBody
        else runCatching { fetchPageBlocks(a.url ?: "") }.getOrDefault(emptyList())
    val res = if (blocks.count { it.level == 0 } >= 2) blocks else listOf(Blk(0, a.text))
    var n = 0
    val seen = HashSet<String>()
    res.filter { b -> if (b.level == -1) { n++; n <= 8 && seen.add(b.img ?: "") } else true }
}

// ---------- Статья дня ----------
suspend fun fetchDay(key: String): Article? = withContext(Dispatchers.IO) {
    val viaFeed = runCatching {
        val j = JSONObject(httpGet("https://ru.wikipedia.org/api/rest_v1/feed/featured/" + key.replace("-", "/")))
        val t = j.getJSONObject("tfa")
        Article(t.getLong("pageid"),
            t.optJSONObject("titles")?.optString("normalized")?.ifEmpty { null } ?: t.optString("title"),
            t.optString("extract"), t.optJSONObject("thumbnail")?.optString("source"), "Статья дня")
    }.getOrNull()?.takeIf { it.text.length > 80 }
    if (viaFeed != null) return@withContext viaFeed
    val d = Calendar.getInstance().get(Calendar.DAY_OF_YEAR)
    val keys = CATS.keys.toList()
    val cat = keys[d % keys.size]
    val qs = CATS[cat]!!.queries
    val list = runCatching { fetchPage(qs[d % qs.size], 0) }.getOrDefault(emptyList()).filter { !isNoise(it) }
    (list.firstOrNull { it.image != null } ?: list.firstOrNull())?.copy(topic = cat)
}

fun loadDay(prefs: SharedPreferences, key: String): Article? =
    prefs.getString("day_$key", null)?.let { parseArticle(it) }

// ---------- Хранение ----------
fun Article.toJson(): String = JSONObject().put("id", id).put("t", title).put("x", text)
    .put("i", image ?: "").put("c", topic).put("s", source).put("u", url ?: "").toString()

fun parseArticle(s: String): Article? = runCatching {
    val o = JSONObject(s)
    Article(o.getLong("id"), o.getString("t"), o.getString("x"), o.optString("i").ifEmpty { null },
        o.optString("c"), o.optString("s").ifEmpty { WIKI }, o.optString("u").ifEmpty { null })
}.getOrNull()

fun loadSaved(p: SharedPreferences): List<Article> =
    (p.getStringSet("saved", emptySet()) ?: emptySet()).mapNotNull { parseArticle(it) }

fun storeSaved(p: SharedPreferences, l: List<Article>) {
    p.edit().putStringSet("saved", l.map { it.toJson() }.toSet()).apply()
}

// Отсев лишнего: списки, страницы значений, слишком короткие заглушки
fun isNoise(a: Article): Boolean {
    val t = a.title.lowercase()
    val x = a.text.lowercase()
    return a.text.length < 150 || t.startsWith("список ") || t.startsWith("категория:") ||
        t.startsWith("хронология") || t.contains("(значения)") || x.contains("может означать")
}

fun interleave(a: List<Article>, b: List<Article>): List<Article> {
    val out = mutableListOf<Article>()
    var i = 0
    while (i < a.size || i < b.size) {
        if (i < a.size) out.add(a[i])
        if (i < b.size) out.add(b[i])
        i++
    }
    return out
}

// ---------- ИИ на телефоне ----------
data class ModelInfo(val title: String, val desc: String, val file: String, val url: String,
                     val mb: Int, val tokens: Int, val chars: Int)

val MODELS = listOf(
    ModelInfo("Лёгкая · Qwen 0.5B", "≈550 МБ. Быстрая, но по-русски слабее и чаще ошибается.",
        "qwen05.task",
        "https://huggingface.co/litert-community/Qwen2.5-0.5B-Instruct/resolve/main/Qwen2.5-0.5B-Instruct_multi-prefill-seq_q8_ekv1280.task",
        550, 1280, 1500),
    ModelInfo("Базовая · Qwen 1.5B", "≈1,6 ГБ, от 4 ГБ памяти. Хороший баланс для статей. Рекомендую.",
        "qwen15.task",
        "https://huggingface.co/litert-community/Qwen2.5-1.5B-Instruct/resolve/main/Qwen2.5-1.5B-Instruct_multi-prefill-seq_q8_ekv1280.task",
        1550, 1280, 1500),
    ModelInfo("Для математики · DeepSeek R1 1.5B", "≈1,7 ГБ, от 6 ГБ памяти. Рассуждает вслух и лучше решает задачи, но отвечает дольше. По-русски средне.",
        "dsr1.task",
        "https://huggingface.co/litert-community/DeepSeek-R1-Distill-Qwen-1.5B/resolve/main/DeepSeek-R1-Distill-Qwen-1.5B_multi-prefill-seq_q8_ekv4096.task",
        1700, 4096, 3500),
    ModelInfo("Мощная · Phi-4 mini 3.8B", "≈3,9 ГБ, нужно от 8 ГБ памяти и место на диске. Самая сильная из списка, но медленная: несколько слов в секунду.",
        "phi4.task",
        "https://huggingface.co/litert-community/Phi-4-mini-instruct/resolve/main/Phi-4-mini-instruct_multi-prefill-seq_q8_ekv4096.task",
        3950, 4096, 3500)
)

// У моделей-«рассуждалок» убираем блок мыслей <think>...</think>
fun stripThink(s: String): String {
    val end = s.indexOf("</think>")
    return if (end >= 0) s.substring(end + 8).trim()
    else if (s.contains("<think>")) "Модель не успела закончить рассуждение. Спросите короче или выберите модель побольше."
    else s
}

object Ai {
    private var llm: LlmInference? = null
    private var loaded: String? = null
    private val lock = Mutex()

    suspend fun download(ctx: Context, m: ModelInfo, onProgress: (Float) -> Unit) = withContext(Dispatchers.IO) {
        val dst = File(ctx.filesDir, m.file)
        if (dst.exists()) return@withContext
        if (ctx.filesDir.usableSpace < (m.mb + 200L) * 1024 * 1024) throw IOException("мало места на телефоне")
        val part = File(ctx.filesDir, m.file + ".part")
        val have = if (part.exists()) part.length() else 0L
        val c = URL(m.url).openConnection() as HttpURLConnection
        c.setRequestProperty("User-Agent", "ScienceFeed/1.0")
        if (have > 0) c.setRequestProperty("Range", "bytes=$have-")
        c.connectTimeout = 15000
        c.readTimeout = 30000
        val code = c.responseCode
        if (code != 200 && code != 206) throw IOException("сервер ответил $code")
        val append = code == 206
        var done = if (append) have else 0L
        val total = done + c.contentLengthLong
        c.inputStream.use { input ->
            FileOutputStream(part, append).use { out ->
                val buf = ByteArray(64 * 1024)
                var last = done
                while (true) {
                    val n = input.read(buf)
                    if (n < 0) break
                    out.write(buf, 0, n)
                    done += n
                    if (total > 0 && done - last > 512 * 1024) { onProgress(done.toFloat() / total); last = done }
                }
            }
        }
        if (!part.renameTo(dst)) throw IOException("не удалось сохранить файл")
    }

    suspend fun ask(ctx: Context, m: ModelInfo, prompt: String): String = lock.withLock {
        withContext(Dispatchers.Default) {
            if (loaded != m.file || llm == null) {
                llm?.close(); llm = null
                val opts = LlmInference.LlmInferenceOptions.builder()
                    .setModelPath(File(ctx.filesDir, m.file).absolutePath)
                    .setMaxTokens(m.tokens)
                    .build()
                llm = LlmInference.createFromOptions(ctx.applicationContext, opts)
                loaded = m.file
            }
            stripThink(llm!!.generateResponse(prompt))
        }
    }

    fun unload() { llm?.close(); llm = null; loaded = null }
}

// ---------- Экран ----------
class MainActivity : ComponentActivity() {
    override fun onDestroy() { Ai.unload(); super.onDestroy() }
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme(colorScheme = lightColorScheme(
                primary = Navy, onPrimary = Color.White,
                background = Paper, surface = Paper,
                onBackground = Ink, onSurface = Ink)) { App() }
        }
    }
}

@Composable
fun Label(a: Article, read: Boolean = false) {
    Row {
        Text(a.topic.uppercase(), color = CATS[a.topic]?.color ?: Navy, fontSize = 11.sp,
            letterSpacing = 1.2.sp, fontWeight = FontWeight.SemiBold)
        Text("  ·  " + a.source + (if (read) "  ·  ПРОЧИТАНО" else ""),
            color = Muted, fontSize = 11.sp, letterSpacing = 0.5.sp)
    }
}

@Composable
fun ArticleCard(a: Article, saved: Boolean, read: Boolean, onOpen: () -> Unit, onSave: () -> Unit) {
    Card(onClick = onOpen, modifier = Modifier.fillMaxWidth(), shape = RoundedCornerShape(4.dp),
        colors = CardDefaults.cardColors(containerColor = Color.White),
        border = BorderStroke(1.dp, Rule)) {
        if (a.image != null) AsyncImage(
            model = a.image, contentDescription = null,
            modifier = Modifier.fillMaxWidth().height(160.dp), contentScale = ContentScale.Crop)
        Column(Modifier.padding(16.dp)) {
            Label(a, read)
            Spacer(Modifier.height(6.dp))
            Text(a.title, fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold,
                fontSize = 20.sp, color = if (read) Muted else Ink)
            Spacer(Modifier.height(6.dp))
            Text(a.text, fontSize = 14.sp, lineHeight = 21.sp, color = Muted,
                maxLines = 4, overflow = TextOverflow.Ellipsis)
            Row {
                TextButton(onClick = onOpen) { Text("Читать") }
                TextButton(onClick = onSave) { Text(if (saved) "Сохранено" else "Сохранить") }
            }
        }
    }
}

@Composable
fun DayCard(a: Article, onOpen: () -> Unit) {
    val date = SimpleDateFormat("d MMMM", Locale.forLanguageTag("ru")).format(Date())
    Card(onClick = onOpen, modifier = Modifier.fillMaxWidth(), shape = RoundedCornerShape(4.dp),
        colors = CardDefaults.cardColors(containerColor = Color.White),
        border = BorderStroke(2.dp, Navy)) {
        if (a.image != null) AsyncImage(
            model = a.image, contentDescription = null,
            modifier = Modifier.fillMaxWidth().height(200.dp), contentScale = ContentScale.Crop)
        Column(Modifier.padding(16.dp)) {
            Text("СТАТЬЯ ДНЯ · " + date.uppercase(), color = Navy, fontSize = 11.sp,
                letterSpacing = 1.4.sp, fontWeight = FontWeight.Bold)
            Spacer(Modifier.height(6.dp))
            Text(a.title, fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold, fontSize = 24.sp, color = Ink)
            Spacer(Modifier.height(6.dp))
            Text(a.text, fontSize = 15.sp, lineHeight = 22.sp, color = Muted, maxLines = 5, overflow = TextOverflow.Ellipsis)
            TextButton(onClick = onOpen) { Text("Читать") }
        }
    }
}

@Composable
fun AiPanel(modifier: Modifier, ready: List<Boolean>, selected: Int, progress: Float?, error: String?,
            advice: String?, adviceBusy: Boolean, onAdvice: () -> Unit,
            onSelect: (Int) -> Unit, onDownload: (Int) -> Unit, onDelete: (Int) -> Unit) {
    Column(modifier.verticalScroll(rememberScrollState()).padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)) {
        Text("Что почитать дальше", fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold, fontSize = 20.sp)
        Text("ИИ посмотрит на ваше избранное (или ленту) и предложит темы.", fontSize = 14.sp, color = Muted)
        Button(onClick = onAdvice, enabled = !adviceBusy, shape = RoundedCornerShape(4.dp),
            colors = ButtonDefaults.buttonColors(containerColor = Navy)) { Text("Получить совет") }
        if (adviceBusy) Row(verticalAlignment = Alignment.CenterVertically) {
            CircularProgressIndicator(modifier = Modifier.size(20.dp), strokeWidth = 2.dp, color = Navy)
            Spacer(Modifier.width(12.dp)); Text("Думаю…", color = Muted)
        } else if (advice != null) Column(Modifier.fillMaxWidth().border(1.dp, Rule, RoundedCornerShape(4.dp)).padding(14.dp)) {
            Text(advice, fontSize = 15.sp, lineHeight = 23.sp)
        }
        HorizontalDivider(color = Rule)
        Text("Модель на телефоне", fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold, fontSize = 20.sp)
        Text("Работает офлайн и ничего не отправляет в интернет. Скачивается один раз: включите Wi-Fi и держите приложение открытым.",
            fontSize = 13.sp, color = Muted)
        if (progress != null) {
            LinearProgressIndicator(progress = { progress }, modifier = Modifier.fillMaxWidth(), color = Navy)
            Text("Загрузка: " + (progress * 100).toInt() + " %", fontSize = 13.sp, color = Muted)
        }
        if (error != null) Text(error, fontSize = 13.sp, color = Color(0xFFB3261E))
        MODELS.forEachIndexed { i, m ->
            Column(Modifier.fillMaxWidth().border(1.dp, Rule, RoundedCornerShape(4.dp)).padding(12.dp)) {
                Text(m.title, fontWeight = FontWeight.SemiBold)
                Text(m.desc, fontSize = 13.sp, color = Muted)
                Row(verticalAlignment = Alignment.CenterVertically) {
                    if (ready[i]) {
                        if (selected == i) Text("Выбрана", color = Navy, modifier = Modifier.padding(12.dp))
                        else TextButton(onClick = { onSelect(i) }) { Text("Выбрать") }
                        TextButton(onClick = { onDelete(i) }, enabled = progress == null) { Text("Удалить") }
                    } else {
                        TextButton(onClick = { onDownload(i) }, enabled = progress == null) { Text("Скачать") }
                    }
                }
            }
        }
        HorizontalDivider(color = Rule)
        Text("В статье: Кратко, Главное, Проще, Термины, Вопросы и «Спросить». В математике: Объясни, Формулы, Пример, Задача, Реши и Проверь.",
            fontSize = 13.sp, color = Muted)
        Text("Маленькая модель может ошибаться. Важное проверяйте по источнику.", fontSize = 13.sp, color = Muted)
    }
}

@Composable
fun Num(label: String, v: String, modifier: Modifier, onChange: (String) -> Unit) {
    OutlinedTextField(value = v, onValueChange = onChange, label = { Text(label, fontSize = 12.sp) },
        singleLine = true, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Text), modifier = modifier)
}

@Composable
fun Solvers() {
    var tool by remember { mutableIntStateOf(0) }
    var a by remember { mutableStateOf("") }
    var b by remember { mutableStateOf("") }
    var c by remember { mutableStateOf("") }
    var out by remember { mutableStateOf<String?>(null) }
    val names = listOf("Квадратное уравнение", "Теорема Пифагора", "Треугольник")
    val labels = listOf(listOf("a", "b", "c"), listOf("катет a", "катет b", "гипотенуза c"), listOf("сторона a", "сторона b", "сторона c"))
    val hints = listOf("ax² + bx + c = 0. Введите коэффициенты (минус ставьте как «-»).",
        "Оставьте пустым одно поле, то, что нужно найти.", "Введите три стороны: посчитаем площадь, углы и радиусы.")
    Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
        Row(Modifier.horizontalScroll(rememberScrollState()), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            names.forEachIndexed { i, n ->
                FilterChip(selected = tool == i, onClick = { tool = i; out = null }, shape = RoundedCornerShape(4.dp),
                    colors = FilterChipDefaults.filterChipColors(selectedContainerColor = Navy, selectedLabelColor = Color.White),
                    label = { Text(n, fontSize = 13.sp) })
            }
        }
        Text(hints[tool], fontSize = 13.sp, color = Muted)
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Num(labels[tool][0], a, Modifier.weight(1f)) { a = it }
            Num(labels[tool][1], b, Modifier.weight(1f)) { b = it }
            Num(labels[tool][2], c, Modifier.weight(1f)) { c = it }
        }
        Button(shape = RoundedCornerShape(4.dp), colors = ButtonDefaults.buttonColors(containerColor = Navy), onClick = {
            val x = num(a)
            val y = num(b)
            val z = num(c)
            out = when (tool) {
                0 -> if (x == null || y == null || z == null) "Введите три числа: a, b и c."
                    else "Уравнение: " + fmt(x) + "x² + (" + fmt(y) + ")x + (" + fmt(z) + ") = 0\n" + solveQuad(x, y, z)
                1 -> solvePyth(x, y, z)
                else -> if (x == null || y == null || z == null) "Введите три стороны." else solveTri(x, y, z)
            }
        }) { Text("Решить") }
        val o = out
        if (o != null) Column(Modifier.fillMaxWidth().border(1.dp, Rule, RoundedCornerShape(4.dp)).padding(12.dp)) {
            Text(o, fontSize = 15.sp, lineHeight = 23.sp, color = Ink)
        }
    }
}

@Composable
fun MathScreen(modifier: Modifier, busy: Boolean, error: String?, onTopic: (MathTopic) -> Unit) {
    LazyColumn(modifier, contentPadding = PaddingValues(12.dp), verticalArrangement = Arrangement.spacedBy(10.dp)) {
        item {
            Text("Алгебра и геометрия", fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold, fontSize = 22.sp)
            Spacer(Modifier.height(4.dp))
            Text("Выберите тему: откроется статья из интернета с картинками и формулами, а ИИ объяснит её, покажет пример, даст задачу и проверит ваше решение.",
                fontSize = 14.sp, color = Muted)
        }
        item {
            Card(modifier = Modifier.fillMaxWidth(), shape = RoundedCornerShape(4.dp),
                colors = CardDefaults.cardColors(containerColor = Color.White), border = BorderStroke(1.dp, Rule)) {
                Column(Modifier.padding(14.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                    Text("Калькуляторы с решением", fontWeight = FontWeight.SemiBold)
                    Text("Считают точно, без ИИ. Для проверки своих ответов.", fontSize = 13.sp, color = Muted)
                    Solvers()
                }
            }
        }
        if (busy) item {
            Row(verticalAlignment = Alignment.CenterVertically) {
                CircularProgressIndicator(modifier = Modifier.size(18.dp), strokeWidth = 2.dp, color = Navy)
                Spacer(Modifier.width(10.dp)); Text("Загружаю тему…", color = Muted)
            }
        }
        if (error != null) item { Text(error, color = Color(0xFFB3261E)) }
        MATH_GROUPS.forEach { (group, list) ->
            item(key = "g_" + group) {
                Text(group.uppercase(), color = CATS[group]?.color ?: Navy, fontSize = 11.sp,
                    letterSpacing = 1.2.sp, fontWeight = FontWeight.SemiBold, modifier = Modifier.padding(top = 8.dp))
            }
            items(list, key = { it.group + it.title }) { t ->
                Card(onClick = { onTopic(t) }, modifier = Modifier.fillMaxWidth(), shape = RoundedCornerShape(4.dp),
                    colors = CardDefaults.cardColors(containerColor = Color.White), border = BorderStroke(1.dp, Rule)) {
                    Row(Modifier.fillMaxWidth().padding(14.dp), horizontalArrangement = Arrangement.SpaceBetween) {
                        Text(t.title, fontSize = 16.sp, color = Ink)
                        Text("›", fontSize = 18.sp, color = Muted)
                    }
                }
            }
        }
    }
}

@Composable
fun Reader(a: Article, isSaved: Boolean, onSave: () -> Unit, onBack: () -> Unit,
           aiReady: Boolean, ask: suspend (String) -> String, onNeedAi: () -> Unit,
           fontSize: Int, onFont: () -> Unit, ctxChars: Int, aiHint: String, onOpen: (Article) -> Unit) {
    val ctx = LocalContext.current
    val uri = LocalUriHandler.current
    val scope = rememberCoroutineScope()
    val math = a.topic == "Алгебра" || a.topic == "Геометрия"
    var blocks by remember(a.id) { mutableStateOf<List<Blk>?>(null) }
    var failed by remember(a.id) { mutableStateOf(false) }
    var hl by remember { mutableStateOf(true) }
    var aiTitle by remember(a.id) { mutableStateOf<String?>(null) }
    var aiOut by remember(a.id) { mutableStateOf<String?>(null) }
    var busy by remember(a.id) { mutableStateOf(false) }
    var mode by remember(a.id) { mutableStateOf<String?>(null) }
    var question by remember(a.id) { mutableStateOf("") }
    var related by remember(a.id) { mutableStateOf<List<Article>>(emptyList()) }
    val orig = a.url ?: ("https://ru.wikipedia.org/?curid=" + a.id)
    LaunchedEffect(a.id) { try { blocks = loadBody(a) } catch (e: Exception) { failed = true } }
    LaunchedEffect(a.id) {
        if (math) related = runCatching {
            fetchPage(a.title, 0).filter { it.id != a.id && !isNoise(it) }.take(4).map { it.copy(topic = a.topic) }
        }.getOrDefault(emptyList())
    }

    fun runAi(title: String, instr: String, share: Float = 1f) {
        if (!aiReady) { onNeedAi(); return }
        val src = digest(blocks ?: emptyList(), a.text, (ctxChars * share).toInt())
        val prompt = instr + "\nОтвечай по-русски. Опирайся на текст статьи и не выдумывай факты.\n\nТекст статьи:\n" + src + "\n\nОтвет:"
        aiTitle = title
        aiOut = null
        busy = true
        scope.launch {
            aiOut = try { ask(prompt).trim() } catch (e: Exception) { "Не удалось: " + e.message } finally { busy = false }
        }
    }

    val tools: List<Pair<String, () -> Unit>> = if (math) listOf(
        "Объясни" to { runAi("ОБЪЯСНЕНИЕ", "Объясни тему простыми словами для школьника: что это, зачем нужно и главные идеи. 5-6 предложений.") },
        "Формулы" to { runAi("ФОРМУЛЫ", "Выпиши основные формулы и определения темы списком. После каждой формулы кратко поясни, что означают буквы.") },
        "Пример" to { runAi("ПРИМЕР", "Приведи один типовой пример задачи по теме и реши его по шагам, каждый шаг с новой строки. В конце напиши ответ.") },
        "Задача" to { runAi("ЗАДАЧА ДЛЯ ТРЕНИРОВКИ", "Придумай одну задачу по теме для тренировки. Напиши только условие, без решения.") },
        "Реши" to { mode = if (mode == "solve") null else "solve" },
        "Проверь" to { mode = if (mode == "check") null else "check" },
        "Спросить" to { mode = if (mode == "ask") null else "ask" }
    ) else listOf(
        "Кратко" to { runAi("КРАТКО", "Перескажи текст тремя короткими пунктами.") },
        "Главное" to { runAi("ГЛАВНОЕ", "Назови главную мысль текста одним предложением и в одном предложении объясни, почему это важно.") },
        "Проще" to { runAi("ПРОЩЕ", "Объясни содержание текста простыми словами, как школьнику, в 4-5 предложениях.") },
        "Термины" to { runAi("ТЕРМИНЫ", "Выпиши 4-5 главных терминов из текста и дай каждому определение в одну строку.") },
        "Вопросы" to { runAi("ПРОВЕРЬ СЕБЯ", "Составь 3 вопроса для самопроверки по тексту и после каждого дай краткий ответ.") },
        "Спросить" to { mode = if (mode == "ask") null else "ask" }
    )

    Scaffold(topBar = {
        TopAppBar(
            title = {},
            navigationIcon = { TextButton(onClick = onBack) { Text("← Назад") } },
            actions = {
                TextButton(onClick = onFont) { Text("Aa") }
                TextButton(onClick = onSave) { Text(if (isSaved) "Сохранено" else "Сохранить") }
            },
            colors = TopAppBarDefaults.topAppBarColors(containerColor = Paper)
        )
    }) { pad ->
        LazyColumn(Modifier.padding(pad), contentPadding = PaddingValues(horizontal = 20.dp, vertical = 8.dp)) {
            item {
                if (a.image != null) {
                    AsyncImage(model = a.image, contentDescription = null,
                        modifier = Modifier.fillMaxWidth().height(220.dp).clip(RoundedCornerShape(4.dp)),
                        contentScale = ContentScale.Crop)
                    Spacer(Modifier.height(16.dp))
                }
                Label(a)
                Spacer(Modifier.height(6.dp))
                Text(a.title, fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold,
                    fontSize = 28.sp, lineHeight = 34.sp, color = Ink)
                val words = blocks?.filter { it.level == 0 }?.sumOf { it.text.split(" ").size } ?: 0
                if (words > 0) Text("≈ " + maxOf(1, words / 180) + " мин чтения", color = Muted, fontSize = 13.sp,
                    modifier = Modifier.padding(top = 6.dp))
                Spacer(Modifier.height(12.dp))
                HorizontalDivider(color = Rule)
                Spacer(Modifier.height(10.dp))
                Row(Modifier.horizontalScroll(rememberScrollState()), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    FilterChip(selected = hl, onClick = { hl = !hl }, shape = RoundedCornerShape(4.dp),
                        colors = FilterChipDefaults.filterChipColors(selectedContainerColor = Mark),
                        label = { Text("Выделение главного") })
                    tools.forEach { (label, act) ->
                        AssistChip(onClick = act, enabled = !busy, shape = RoundedCornerShape(4.dp), label = { Text(label) })
                    }
                }
                if (math) Text(aiHint, fontSize = 12.sp, color = Muted, modifier = Modifier.padding(top = 6.dp))
                val md = mode
                if (md != null) {
                    Spacer(Modifier.height(8.dp))
                    OutlinedTextField(value = question, onValueChange = { question = it },
                        modifier = Modifier.fillMaxWidth(), minLines = 2, maxLines = 6,
                        placeholder = { Text(when (md) { "solve" -> "Условие задачи"; "check" -> "Ваше решение"; else -> "Вопрос по статье" }) })
                    TextButton(enabled = question.isNotBlank() && !busy, onClick = {
                        when (md) {
                            "solve" -> runAi("РЕШЕНИЕ", "Реши задачу по шагам, каждый шаг с новой строки. Проверь вычисления и в конце напиши ответ. Задача: " + question, 0.4f)
                            "check" -> runAi("ПРОВЕРКА РЕШЕНИЯ", "Проверь решение ученика: найди ошибки, если они есть, и напиши правильный ответ. Решение ученика: " + question, 0.4f)
                            else -> runAi("ОТВЕТ", "Ответь на вопрос по тексту. Если ответа в тексте нет, так и скажи. Вопрос: " + question)
                        }
                    }) { Text(when (md) { "solve" -> "Решить"; "check" -> "Проверить"; else -> "Спросить" }) }
                }
                val title = aiTitle
                if (title != null) {
                    Spacer(Modifier.height(10.dp))
                    Column(Modifier.fillMaxWidth().border(1.dp, Rule, RoundedCornerShape(4.dp)).padding(14.dp)) {
                        Text(title + " · ИИ, ВОЗМОЖНЫ НЕТОЧНОСТИ", fontSize = 11.sp, letterSpacing = 1.sp,
                            color = Muted, fontWeight = FontWeight.SemiBold)
                        Spacer(Modifier.height(6.dp))
                        val out = aiOut
                        if (out == null) Row(verticalAlignment = Alignment.CenterVertically) {
                            CircularProgressIndicator(modifier = Modifier.size(18.dp), strokeWidth = 2.dp, color = Navy)
                            Spacer(Modifier.width(10.dp))
                            Text("Думаю…", color = Muted)
                        } else Text(out, fontSize = 15.sp, lineHeight = 23.sp, color = Ink)
                        if (math && out != null) Text("Проверяйте вычисления: для точного ответа есть калькуляторы на вкладке «Математика».",
                            fontSize = 12.sp, color = Muted, modifier = Modifier.padding(top = 8.dp))
                    }
                }
                Spacer(Modifier.height(14.dp))
            }
            val list = blocks
            if (list == null) {
                item {
                    Box(Modifier.fillMaxWidth().padding(24.dp), contentAlignment = Alignment.Center) {
                        if (failed) Text("Не удалось загрузить статью. Проверьте соединение.", color = Muted)
                        else CircularProgressIndicator(color = Navy)
                    }
                }
            } else {
                items(list) { b ->
                    when {
                        b.level == -1 -> AsyncImage(model = b.img, contentDescription = null,
                            modifier = Modifier.fillMaxWidth().padding(vertical = 8.dp).clip(RoundedCornerShape(4.dp)),
                            contentScale = ContentScale.FillWidth)
                        b.level == 0 -> {
                            val txt = remember(b.text, hl) { if (hl) highlighted(b.text) else AnnotatedString(b.text) }
                            Text(txt, fontSize = fontSize.sp, lineHeight = (fontSize * 1.55f).sp, color = Ink,
                                modifier = Modifier.padding(bottom = 12.dp))
                        }
                        b.level == 2 -> Text(b.text, fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold,
                            fontSize = 21.sp, color = Ink, modifier = Modifier.padding(top = 18.dp, bottom = 8.dp))
                        else -> Text(b.text, fontFamily = FontFamily.Serif, fontWeight = FontWeight.SemiBold,
                            fontSize = 18.sp, color = Ink, modifier = Modifier.padding(top = 12.dp, bottom = 6.dp))
                    }
                }
                if (related.isNotEmpty()) item {
                    Column {
                        Spacer(Modifier.height(8.dp))
                        Text("ПОХОЖИЕ МАТЕРИАЛЫ", color = Muted, fontSize = 11.sp, letterSpacing = 1.2.sp, fontWeight = FontWeight.SemiBold)
                        related.forEach { r -> TextButton(onClick = { onOpen(r) }) { Text(r.title) } }
                    }
                }
                item {
                    Spacer(Modifier.height(12.dp))
                    HorizontalDivider(color = Rule)
                    Row(verticalAlignment = Alignment.CenterVertically) {
                        TextButton(onClick = {
                            val i = Intent(Intent.ACTION_SEND).apply {
                                type = "text/plain"
                                putExtra(Intent.EXTRA_TEXT, a.title + "\n" + orig)
                            }
                            ctx.startActivity(Intent.createChooser(i, null).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK))
                        }) { Text("Поделиться") }
                        TextButton(onClick = { uri.openUri(orig) }) { Text("Источник: " + a.source) }
                    }
                }
            }
        }
    }
}

@Composable
fun App() {
    val ctx = LocalContext.current
    val prefs = remember { ctx.getSharedPreferences("sf", Context.MODE_PRIVATE) }
    val scope = rememberCoroutineScope()
    var tab by remember { mutableIntStateOf(0) }
    var topic by remember { mutableStateOf("Всё") }
    var source by remember { mutableStateOf(ALL) }
    var searchOpen by remember { mutableStateOf(false) }
    var searchText by remember { mutableStateOf("") }
    var activeQuery by remember { mutableStateOf<String?>(null) }
    var saved by remember { mutableStateOf(loadSaved(prefs)) }
    var readIds by remember {
        mutableStateOf((prefs.getStringSet("read", emptySet()) ?: emptySet()).mapNotNull { it.toLongOrNull() }.toSet())
    }
    var reading by remember { mutableStateOf<Article?>(null) }
    var day by remember { mutableStateOf<Article?>(null) }
    var fontSize by remember { mutableIntStateOf(prefs.getInt("font", 17)) }
    val feed = remember { mutableStateListOf<Article>() }
    val offsets = remember { mutableMapOf<String, Int>() }
    var rssCache by remember { mutableStateOf<List<Article>?>(null) }
    var exhausted by remember { mutableStateOf(false) }
    var loading by remember { mutableStateOf(false) }
    var error by remember { mutableStateOf<String?>(null) }
    var mathBusy by remember { mutableStateOf(false) }
    var mathError by remember { mutableStateOf<String?>(null) }
    val listState = rememberLazyListState()

    var aiTick by remember { mutableIntStateOf(0) }
    val ready = remember(aiTick) { MODELS.map { File(ctx.filesDir, it.file).exists() } }
    var selected by remember { mutableIntStateOf(prefs.getInt("ai", 1)) }
    val active = if (ready[selected]) selected else ready.indexOfFirst { it }
    val aiReady = active >= 0
    var progress by remember { mutableStateOf<Float?>(null) }
    var aiError by remember { mutableStateOf<String?>(null) }
    var advice by remember { mutableStateOf<String?>(null) }
    var adviceBusy by remember { mutableStateOf(false) }
    val askFn: suspend (String) -> String = { p -> Ai.ask(ctx, MODELS[active], p) }

    BackHandler(enabled = reading != null || tab != 0) {
        if (reading != null) reading = null else tab = 0
    }

    fun toggleSave(a: Article) {
        saved = if (saved.any { it.id == a.id }) saved.filter { it.id != a.id } else saved + a
        storeSaved(prefs, saved)
    }

    fun openArticle(a: Article) {
        reading = a
        readIds = readIds + a.id
        prefs.edit().putStringSet("read", readIds.map { it.toString() }.toSet()).apply()
    }

    fun openMath(t: MathTopic) {
        if (mathBusy) return
        mathBusy = true
        mathError = null
        scope.launch {
            try {
                val r = fetchPage(t.query, 0)
                val best = r.firstOrNull { !isNoise(it) } ?: r.firstOrNull()
                if (best == null) mathError = "Тема не найдена. Проверьте интернет."
                else openArticle(best.copy(topic = t.group, title = t.title))
            } catch (e: Exception) {
                mathError = "Нет соединения с интернетом."
            } finally { mathBusy = false }
        }
    }

    fun load(reset: Boolean) {
        if (loading && !reset) return
        if (exhausted && !reset) return
        scope.launch {
            loading = true
            error = null
            try {
                if (reset) { feed.clear(); offsets.clear(); exhausted = false }
                val wantWiki = source == ALL || source == WIKI || activeQuery != null
                val wantRss = activeQuery == null && source != WIKI
                var rss = emptyList<Article>()
                if (reset && wantRss) {
                    if (rssCache == null) rssCache = loadRss()
                    rss = (rssCache ?: emptyList()).filter { source == ALL || it.source == source }
                }
                var wiki = emptyList<Article>()
                if (wantWiki) {
                    val cat = if (topic == "Всё") CATS.keys.random() else topic
                    val q = activeQuery ?: CATS[cat]!!.queries.random()
                    val off = offsets[q] ?: 0
                    val raw = fetchPage(q, off)
                    offsets[q] = off + 10
                    if (raw.isEmpty() && !reset) exhausted = true
                    wiki = raw.filter { !isNoise(it) }.map { it.copy(topic = if (activeQuery != null) "Поиск" else cat) }
                } else exhausted = true
                val have = feed.map { it.id }.toSet()
                val merged = if (reset) interleave(rss, wiki) else wiki
                feed.addAll(merged.filter { it.id !in have })
            } catch (e: Exception) {
                error = "Нет соединения. Нажмите «Обновить»."
            } finally {
                loading = false
            }
        }
    }

    fun download(i: Int) {
        if (progress != null) return
        aiError = null
        progress = 0f
        scope.launch {
            try {
                Ai.download(ctx, MODELS[i]) { progress = it }
                selected = i
                prefs.edit().putInt("ai", i).apply()
            } catch (e: Exception) {
                aiError = "Ошибка загрузки: " + e.message + ". Нажмите «Скачать» ещё раз, загрузка продолжится."
            } finally { progress = null; aiTick++ }
        }
    }

    fun getAdvice() {
        if (!aiReady) { aiError = "Сначала скачайте модель ниже."; return }
        val titles = (if (saved.isNotEmpty()) saved.map { it.title } else feed.map { it.title }).takeLast(8)
        if (titles.isEmpty()) { advice = "Пока нечего анализировать: откройте ленту или сохраните пару статей."; return }
        val prompt = "Ты помощник по саморазвитию. Пользователю интересны статьи: " + titles.joinToString("; ") + ". " +
            "Предложи 3 темы, которые стоит прочитать дальше, и в одну строку объясни, зачем каждая. " +
            "Отвечай по-русски, коротко, списком."
        advice = null
        adviceBusy = true
        scope.launch {
            advice = try { askFn(prompt).trim() } catch (e: Exception) { "Не удалось: " + e.message } finally { adviceBusy = false }
        }
    }

    LaunchedEffect(topic, source, activeQuery) { load(true) }
    LaunchedEffect(Unit) {
        val key = SimpleDateFormat("yyyy-MM-dd", Locale.US).format(Date())
        day = loadDay(prefs, key) ?: fetchDay(key)?.also { prefs.edit().putString("day_$key", it.toJson()).apply() }
    }
    LaunchedEffect(listState, tab) {
        snapshotFlow {
            val li = listState.layoutInfo
            (li.visibleItemsInfo.lastOrNull()?.index ?: 0) to li.totalItemsCount
        }.collect { (last, total) -> if (tab == 0 && total > 0 && last >= total - 3) load(false) }
    }

    val cur = reading
    if (cur != null) {
        Reader(cur, saved.any { it.id == cur.id }, { toggleSave(cur) }, { reading = null },
            aiReady, askFn, { reading = null; tab = 3 }, fontSize,
            {
                fontSize = if (fontSize >= 21) 15 else fontSize + 2
                prefs.edit().putInt("font", fontSize).apply()
            },
            if (aiReady) MODELS[active].chars else 1500,
            if (aiReady) "Модель: " + MODELS[active].title + ". Для задач лучше DeepSeek R1 или Phi-4 (вкладка ИИ)."
                else "Чтобы ИИ работал, скачайте модель во вкладке ИИ.",
            { openArticle(it) })
    } else {
        Scaffold(
            topBar = {
                TopAppBar(
                    title = {
                        Text(when (tab) { 0 -> "Наука"; 1 -> "Математика"; 2 -> "Избранное"; else -> "ИИ" },
                            fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold)
                    },
                    actions = {
                        if (tab == 0) {
                            TextButton(onClick = { searchOpen = !searchOpen }) { Text("Поиск") }
                            TextButton(onClick = { rssCache = null; load(true) }) { Text("Обновить") }
                        }
                    },
                    colors = TopAppBarDefaults.topAppBarColors(containerColor = Paper)
                )
            },
            bottomBar = {
                NavigationBar(containerColor = Color.White) {
                    listOf("Лента", "Математика", "Избранное", "ИИ").forEachIndexed { i, t ->
                        NavigationBarItem(selected = tab == i, onClick = { tab = i }, icon = {},
                            label = { Text(t, fontSize = 14.sp) },
                            colors = NavigationBarItemDefaults.colors(selectedTextColor = Navy, indicatorColor = Rule))
                    }
                }
            }
        ) { pad ->
            when (tab) {
                0 -> Column(Modifier.padding(pad)) {
                    if (searchOpen) Row(Modifier.padding(horizontal = 12.dp), verticalAlignment = Alignment.CenterVertically) {
                        OutlinedTextField(value = searchText, onValueChange = { searchText = it },
                            modifier = Modifier.weight(1f), singleLine = true,
                            placeholder = { Text("Найти в Википедии") },
                            keyboardOptions = KeyboardOptions(imeAction = ImeAction.Search),
                            keyboardActions = KeyboardActions(onSearch = {
                                if (searchText.isNotBlank()) { activeQuery = searchText.trim(); searchOpen = false }
                            }))
                        TextButton(onClick = {
                            if (searchText.isNotBlank()) { activeQuery = searchText.trim(); searchOpen = false }
                        }) { Text("Найти") }
                    }
                    val chipColors = FilterChipDefaults.filterChipColors(
                        selectedContainerColor = Navy, selectedLabelColor = Color.White)
                    if (activeQuery != null) Row(Modifier.padding(horizontal = 12.dp)) {
                        AssistChip(onClick = { activeQuery = null; searchText = "" }, shape = RoundedCornerShape(4.dp),
                            label = { Text("Поиск: " + activeQuery + "  ✕") })
                    }
                    Row(Modifier.horizontalScroll(rememberScrollState()).padding(horizontal = 12.dp),
                        horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                        (listOf("Всё") + CATS.keys).forEach { t ->
                            FilterChip(selected = t == topic, onClick = { topic = t },
                                shape = RoundedCornerShape(4.dp), colors = chipColors,
                                label = { Text(t, fontSize = 13.sp) })
                        }
                    }
                    Row(Modifier.horizontalScroll(rememberScrollState()).padding(horizontal = 12.dp),
                        horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                        SOURCES.forEach { s ->
                            FilterChip(selected = s == source, onClick = { source = s },
                                shape = RoundedCornerShape(4.dp), colors = chipColors,
                                label = { Text(s, fontSize = 12.sp) })
                        }
                    }
                    val shown = feed.filter { topic == "Всё" || it.topic == topic }
                    val d = day
                    LazyColumn(state = listState, contentPadding = PaddingValues(12.dp),
                        verticalArrangement = Arrangement.spacedBy(12.dp)) {
                        if (d != null && activeQuery == null && topic == "Всё" && source == ALL) {
                            item(key = "day") { DayCard(d) { openArticle(d) } }
                        }
                        items(shown, key = { it.id }) { a ->
                            ArticleCard(a, saved.any { it.id == a.id }, a.id in readIds,
                                { openArticle(a) }, { toggleSave(a) })
                        }
                        item(key = "foot") {
                            Box(Modifier.fillMaxWidth().padding(16.dp), contentAlignment = Alignment.Center) {
                                if (loading) CircularProgressIndicator(color = Navy)
                                else if (error != null) Text(error!!, color = Muted)
                                else if (shown.isEmpty()) Text("Ничего не найдено. Выберите другую тему или источник.", color = Muted)
                            }
                        }
                    }
                }
                1 -> MathScreen(Modifier.padding(pad), mathBusy, mathError) { openMath(it) }
                2 -> LazyColumn(Modifier.padding(pad), contentPadding = PaddingValues(12.dp),
                    verticalArrangement = Arrangement.spacedBy(12.dp)) {
                    if (saved.isEmpty()) item {
                        Text("Пока ничего не сохранено. Нажмите «Сохранить» на карточке.", color = Muted,
                            modifier = Modifier.padding(16.dp))
                    }
                    items(saved, key = { it.id }) { a ->
                        ArticleCard(a, true, a.id in readIds, { openArticle(a) }, { toggleSave(a) })
                    }
                }
                else -> AiPanel(Modifier.padding(pad), ready, active.coerceAtLeast(0), progress, aiError,
                    advice, adviceBusy, { getAdvice() },
                    { selected = it; prefs.edit().putInt("ai", it).apply() },
                    { download(it) },
                    { i -> Ai.unload(); File(ctx.filesDir, MODELS[i].file).delete(); aiTick++ })
            }
        }
    }
}
