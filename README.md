package com.example.uygulama_alisveris_listesi_2

import android.content.Context
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.material3.TextField
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import java.io.IOException
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext

suspend fun urunleriOku(context: Context): List<String> {
    return withContext(Dispatchers.IO) {
        val dosya = context.getFileStreamPath("urunler.txt")
        if (dosya.exists()) dosya.readLines() else emptyList()
    }
}

suspend fun urunleriKaydet(context: Context, liste: List<String>) {
    withContext(Dispatchers.IO) {
        val dosya = context.getFileStreamPath("urunler.txt")
        dosya.writeText(liste.joinToString("\n"))
    }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val context = this@MainActivity
            val kapsam = rememberCoroutineScope()
            val urunler = remember { mutableStateListOf<String>() }
            val urunYazisi = remember { mutableStateOf("") }
            val mesaj = remember { mutableStateOf("") }
            val mesgul = remember { mutableStateOf(true) }
            val hazir = remember { mutableStateOf(false) }

            LaunchedEffect(Unit) {
                try {
                    val kayitlar = urunleriOku(context)
                    urunler.clear()
                    urunler.addAll(kayitlar)
                    hazir.value = true
                    mesaj.value = "Liste yuklendi."
                } catch (e: IOException) {
                    mesaj.value = "Okunamadi. Uygulamayi tekrar acin."
                } finally {
                    mesgul.value = false
                }
            }

            fun listeyiGuncelle(yeni: List<String>, girisiTemizle: Boolean) {
                if (mesgul.value || !hazir.value) return
                mesgul.value = true
                kapsam.launch {
                    try {
                        urunleriKaydet(context, yeni)
                        urunler.clear()
                        urunler.addAll(yeni)
                        if (girisiTemizle) urunYazisi.value = ""
                        mesaj.value = "Kaydedildi."
                    } catch (e: IOException) {
                        mesaj.value = "Kaydedilemedi. Tekrar deneyin."
                    } finally {
                        mesgul.value = false
                    }
                }
            }

            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .safeDrawingPadding()
                    .padding(24.dp)
            ) {
                Text("Alisveris Listesi", fontSize = 28.sp)
                TextField(
                    value = urunYazisi.value,
                    onValueChange = { urunYazisi.value = it },
                    label = { Text("Urun adi") },
                    singleLine = true,
                    enabled = hazir.value && !mesgul.value,
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(top = 16.dp)
                )
                Button(
                    onClick = {
                        // urun dosyasinda tek satir olmasini saglar.
                        val urun = urunYazisi.value
                            .replace("\n", " ")
                            .replace("\r", " ")
                            .trim()
                        if (urun.isEmpty()) {
                            mesaj.value = "Urun adi yazin."
                        } else {
                            val yeni = urunler.toMutableList()
                            yeni.add(urun)
                            listeyiGuncelle(yeni, true)
                        }
                    },
                    enabled = hazir.value && !mesgul.value,
                    modifier = Modifier.padding(top = 12.dp)
                ) {
                    Text("Ekle")
                }

                if (mesgul.value) Text("Islem yapiliyor...")
                else Text(mesaj.value)

                if (hazir.value) {
                    Text("Urun sayisi: ${urunler.size}")
                    if (urunler.isEmpty()) Text("Henuz urun eklenmedi.")
                }

                LazyColumn(
                    modifier = Modifier
                        .weight(1f)
                        .padding(top = 12.dp)
                ) {
                    itemsIndexed(urunler) { index, urun ->
                        Row(
                            modifier = Modifier.fillMaxWidth(),
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            Text(urun, modifier = Modifier.weight(1f))
                            Button(
                                onClick = {
                                    val yeni = urunler.toMutableList()
                                    yeni.removeAt(index)
                                    listeyiGuncelle(yeni, false)
                                },
                                enabled = hazir.value && !mesgul.value
                            ) {
                                Text("Sil")
                            }
                        }
                    }
                }
            }
        }
    }
}
