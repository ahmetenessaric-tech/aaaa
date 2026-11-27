
package com.example.uygulama_alisveris_listesi_1

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.material3.TextField
import androidx.compose.runtime.mutableStateListOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val urunYazisi = remember { mutableStateOf("") }
            val uyari = remember { mutableStateOf("") }
            val urunler = remember { mutableStateListOf<String>() }

            Column(
                modifier = Modifier.fillMaxSize()
                    .safeDrawingPadding().imePadding().padding(24.dp)
            ) {
                Text("Alışveriş Listesi", fontSize = 28.sp)

                TextField(
                    value = urunYazisi.value,
                    onValueChange = { urunYazisi.value = it },
                    label = { Text("Ürün adı") },
                    singleLine = true,
                    modifier = Modifier.fillMaxWidth().padding(top = 16.dp)
                )

                Button(onClick = {
                    val urun = urunYazisi.value.trim()
                    if (urun.isEmpty()) {
                        uyari.value = "Ürün adı yazın."
                    } else {
                        urunler.add(urun)
                        urunYazisi.value = ""
                        uyari.value = ""
                    }
                }) { Text("EKLE") }

                if (uyari.value.isNotEmpty()) {
                    Text(uyari.value)
                }

                Text(
                    "Ürün sayısı: ${urunler.size}",
                    modifier = Modifier.padding(top = 12.dp)
                )

                if (urunler.isEmpty()) {
                    Text("Henüz ürün eklenmedi.")
                }

                LazyColumn(
                    modifier = Modifier.weight(1f).padding(top = 12.dp)
                ) {
                    itemsIndexed(urunler) { index, urun ->
                        Row(
                            modifier = Modifier.fillMaxWidth(),
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            Text(urun, modifier = Modifier.weight(1f))
                            Button(onClick = {
                                urunler.removeAt(index)
                            }) { Text("SİL") }
                        }
                    }
                }
            }
        }
    }
}