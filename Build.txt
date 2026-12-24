set -e
P=android
mkdir -p $P/app/src/main/java/org/shia/library $P/app/src/main/assets $P/app/src/main/res/drawable $P/app/src/main/res/values
ls -la
SRC_HTML=""
SRC_HTML=$(ls -t *.html 2>/dev/null | head -1)
if [ -z "$SRC_HTML" ]; then echo "ERROR: no html file in repo root"; exit 1; fi
echo "Using html: $SRC_HTML"
cp "$SRC_HTML" $P/app/src/main/assets/index.html
PD=node_modules/pdfjs-dist
find $PD -name 'pdf*.min.js' | head -20
SRC=""
for d in es5/build legacy/build build; do
  if [ -f "$PD/$d/pdf.min.js" ] && [ -f "$PD/$d/pdf.worker.min.js" ]; then SRC="$PD/$d"; break; fi
done
if [ -z "$SRC" ]; then echo "pdf.js files not found"; exit 1; fi
echo "Using $SRC"
rm -rf $P/app/src/main/assets/cmaps $P/app/src/main/assets/standard_fonts
cp "$SRC/pdf.min.js" $P/app/src/main/assets/
cp "$SRC/pdf.worker.min.js" $P/app/src/main/assets/
cp node_modules/pako/dist/pako.min.js $P/app/src/main/assets/ 2>/dev/null || echo "pako missing"
# Arabic glyph maps + fonts for pdf.js (without these Arabic shows as symbols)
for d in "$PD/cmaps" "$PD/legacy/build/cmaps" "$PD/build/cmaps"; do if [ -d "$d" ]; then cp -r "$d" $P/app/src/main/assets/cmaps; break; fi; done
for d in "$PD/standard_fonts" "$PD/legacy/build/standard_fonts" "$PD/build/standard_fonts"; do if [ -d "$d" ]; then cp -r "$d" $P/app/src/main/assets/standard_fonts; break; fi; done
ls $P/app/src/main/assets/
ls $P/app/src/main/assets/cmaps/*.bcmap >/dev/null 2>&1 || { echo "ERROR: cmaps missing - Arabic will be garbled"; exit 1; }
echo "cmaps OK: $(ls $P/app/src/main/assets/cmaps/*.bcmap | wc -l) files"
cat > $P/settings.gradle <<'EOF'
pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement { repositories { google(); mavenCentral() } }
rootProject.name = 'ShiaLibrary'
include ':app'
EOF
cat > $P/build.gradle <<'EOF'
plugins { id 'com.android.application' version '8.2.2' apply false }
EOF
cat > $P/gradle.properties <<'EOF'
android.useAndroidX=true
org.gradle.jvmargs=-Xmx2g
EOF
cat > $P/app/build.gradle <<'EOF'
plugins { id 'com.android.application' }
android {
    namespace 'org.shia.library'
    compileSdk 34
    defaultConfig {
        applicationId 'org.shia.library'
        minSdk 21
        targetSdk 34
        versionCode 18
        versionName '18'
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    aaptOptions { noCompress 'js', 'html', 'bcmap', 'pfb', 'ttf', 'otf', 'woff', 'woff2' }
}
dependencies { implementation 'androidx.webkit:webkit:1.8.0' }
EOF
cat > $P/app/src/main/AndroidManifest.xml <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <application
        android:label="المكتبة الشيعية"
        android:icon="@drawable/ic_launcher"
        android:allowBackup="true"
        android:usesCleartextTraffic="true"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize|keyboardHidden|screenLayout|smallestScreenSize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
EOF
cat > $P/app/src/main/res/drawable/ic_launcher.xml <<'EOF'
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="96dp" android:height="96dp" android:viewportWidth="96" android:viewportHeight="96">
    <path android:fillColor="#0F3D32" android:pathData="M20,0H76Q96,0 96,20V76Q96,96 76,96H20Q0,96 0,76V20Q0,0 20,0Z"/>
    <path android:fillColor="#1B5748" android:pathData="M23,23h50v50h-50zM48,12.6L83.4,48L48,83.4L12.6,48Z"/>
    <path android:strokeColor="#C9A227" android:strokeWidth="2.5" android:fillColor="#00000000" android:pathData="M48,7a41,41 0,1 1,-0.1 0Z"/>
    <path android:fillColor="#F6EFE2" android:pathData="M46,34C38,28 28,28 20,31V62C28,59 38,60 46,66ZM50,34C58,28 68,28 76,31V62C68,59 58,60 50,66Z"/>
    <path android:strokeColor="#C9A227" android:strokeWidth="2" android:fillColor="#00000000" android:pathData="M26,39q8,-2 14,2M26,47q8,-2 14,2M70,39q-8,-2 -14,2M70,47q-8,-2 -14,2"/>
    <path android:fillColor="#F2D58A" android:pathData="M18,64C28,61 39,63 48,70C57,63 68,61 78,64V68C68,66 57,68 48,75C39,68 28,66 18,68ZM48,17l3,6l6,3l-6,3l-3,6l-3,-6l-6,-3l6,-3Z"/>
</vector>
EOF
cat > $P/app/src/main/java/org/shia/library/MainActivity.java <<'EOF'
package org.shia.library;

import android.app.Activity;
import android.content.Intent;
import android.net.Uri;
import android.os.Bundle;
import android.webkit.JavascriptInterface;
import android.webkit.ValueCallback;
import android.webkit.WebChromeClient;
import android.webkit.WebResourceRequest;
import android.webkit.WebResourceResponse;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import androidx.webkit.WebViewAssetLoader;
import java.io.ByteArrayOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import org.json.JSONArray;
import org.json.JSONObject;

public class MainActivity extends Activity {
    private static final String HOST = "appassets.androidplatform.net";
    private WebView web;
    private ValueCallback<Uri[]> chooser;
    private File booksDir;

    @Override
    protected void onCreate(Bundle state) {
        super.onCreate(state);
        booksDir = new File(getFilesDir(), "books");
        booksDir.mkdirs();
        web = new WebView(this);
        setContentView(web);
        WebSettings s = web.getSettings();
        s.setJavaScriptEnabled(true);
        s.setDomStorageEnabled(true);
        s.setAllowFileAccess(false);
        s.setAllowContentAccess(true);
        final WebViewAssetLoader loader = new WebViewAssetLoader.Builder()
                .addPathHandler("/assets/", new WebViewAssetLoader.AssetsPathHandler(this))
                .addPathHandler("/books/", new WebViewAssetLoader.InternalStoragePathHandler(this, booksDir))
                .build();
        web.addJavascriptInterface(new Bridge(), "Android");
        web.setWebViewClient(new WebViewClient() {
            @Override
            public WebResourceResponse shouldInterceptRequest(WebView v, WebResourceRequest r) {
                return loader.shouldInterceptRequest(r.getUrl());
            }
            @Override
            public boolean shouldOverrideUrlLoading(WebView v, WebResourceRequest r) {
                return openOutside(r.getUrl());
            }
            @Override
            @SuppressWarnings("deprecation")
            public boolean shouldOverrideUrlLoading(WebView v, String url) {
                return openOutside(Uri.parse(url));
            }
        });
        web.setWebChromeClient(new WebChromeClient() {
            @Override
            public boolean onShowFileChooser(WebView v, ValueCallback<Uri[]> cb, FileChooserParams p) {
                if (chooser != null) chooser.onReceiveValue(null);
                chooser = cb;
                Intent i = new Intent(Intent.ACTION_GET_CONTENT);
                i.addCategory(Intent.CATEGORY_OPENABLE);
                i.setType("*/*");
                i.putExtra(Intent.EXTRA_MIME_TYPES, new String[]{"application/pdf", "application/octet-stream", "text/plain", "text/html"});
                i.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);
                if (p.getMode() == FileChooserParams.MODE_OPEN_MULTIPLE) {
                    i.putExtra(Intent.EXTRA_ALLOW_MULTIPLE, true);
                }
                try {
                    startActivityForResult(Intent.createChooser(i, "اختر ملف PDF"), 1);
                } catch (Exception e) {
                    chooser = null;
                    cb.onReceiveValue(null);
                    return false;
                }
                return true;
            }
        });
        if (state != null) {
            web.restoreState(state);
        } else {
            web.loadUrl("https://" + HOST + "/assets/index.html");
        }
    }

    /** Called from the page: downloads, lists and removes books inside the app. */
    private class Bridge {
        @JavascriptInterface
        public void get(final String rid, final String url) {
            new Thread(new Runnable() {
                public void run() {
                    String out = "";
                    boolean ok = false;
                    try {
                        HttpURLConnection c = open(url);
                        InputStream in = c.getInputStream();
                        ByteArrayOutputStream bo = new ByteArrayOutputStream();
                        byte[] b = new byte[8192];
                        int n;
                        while ((n = in.read(b)) > 0) bo.write(b, 0, n);
                        in.close();
                        out = bo.toString("UTF-8");
                        ok = true;
                    } catch (Exception e) { }
                    js("__net(" + JSONObject.quote(rid) + "," + ok + "," + JSONObject.quote(out) + ")");
                }
            }).start();
        }

        @JavascriptInterface
        public void download(final String id, final String url) {
            new Thread(new Runnable() {
                public void run() {
                    String sid = safe(id);
                    File tmp = new File(booksDir, sid + ".part");
                    File dst = new File(booksDir, sid + ".pdf");
                    boolean ok = false;
                    try {
                        HttpURLConnection c = open(url);
                        long len = c.getContentLength();
                        InputStream in = c.getInputStream();
                        FileOutputStream fo = new FileOutputStream(tmp);
                        byte[] b = new byte[16384];
                        int n, last = -1;
                        long got = 0;
                        while ((n = in.read(b)) > 0) {
                            fo.write(b, 0, n);
                            got += n;
                            if (len > 0) {
                                int p = (int) (got * 99 / len);
                                if (p != last) { last = p; js("__dl(" + JSONObject.quote(id) + "," + p + ")"); }
                            }
                        }
                        fo.close();
                        in.close();
                        byte[] h = new byte[5];
                        FileInputStream fi = new FileInputStream(tmp);
                        int r = fi.read(h);
                        fi.close();
                        String lu = url.toLowerCase();
                        boolean pdfHead = r >= 4 && h[0] == '%' && h[1] == 'P' && h[2] == 'D' && h[3] == 'F';
                        boolean otherBook = lu.contains(".epub") || lu.contains(".bok") || lu.contains(".txt") || lu.contains(".htm");
                        ok = tmp.length() > 1000 && (pdfHead || otherBook);
                        if (ok) { dst.delete(); ok = tmp.renameTo(dst); }
                    } catch (Exception e) { ok = false; }
                    if (!ok) tmp.delete();
                    js("__dl(" + JSONObject.quote(id) + "," + (ok ? 100 : -1) + ")");
                }
            }).start();
        }

        @JavascriptInterface
        public String list() {
            JSONArray a = new JSONArray();
            File[] fs = booksDir.listFiles();
            if (fs != null) {
                for (File f : fs) {
                    String n = f.getName();
                    if (n.endsWith(".pdf")) a.put(n.substring(0, n.length() - 4));
                }
            }
            return a.toString();
        }

        @JavascriptInterface
        public void keepOn(final boolean on) {
            runOnUiThread(new Runnable() {
                public void run() { web.setKeepScreenOn(on); }
            });
        }

        @JavascriptInterface
        public void remove(String id) {
            new File(booksDir, safe(id) + ".pdf").delete();
        }
    }

    private static String safe(String id) {
        return id.replaceAll("[^A-Za-z0-9_-]", "_");
    }

    private void js(final String code) {
        runOnUiThread(new Runnable() {
            public void run() { web.evaluateJavascript(code, null); }
        });
    }

    private HttpURLConnection open(String url) throws IOException {
        for (int i = 0; i < 6; i++) {
            HttpURLConnection c = (HttpURLConnection) new URL(url).openConnection();
            c.setConnectTimeout(20000);
            c.setReadTimeout(120000);
            c.setInstanceFollowRedirects(false);
            c.setRequestProperty("User-Agent", "Mozilla/5.0 (Linux; Android) ShiaLibrary");
            int code = c.getResponseCode();
            if (code >= 300 && code < 400) {
                String loc = c.getHeaderField("Location");
                c.disconnect();
                if (loc == null) throw new IOException("redirect");
                url = new URL(new URL(url), loc).toString();
                continue;
            }
            if (code >= 400) throw new IOException("http " + code);
            return c;
        }
        throw new IOException("too many redirects");
    }

    private boolean openOutside(Uri u) {
        if (HOST.equals(u.getHost())) return false;
        try {
            startActivity(new Intent(Intent.ACTION_VIEW, u));
        } catch (Exception ignored) { }
        return true;
    }

    @Override
    protected void onActivityResult(int req, int res, Intent data) {
        if (req == 1 && chooser != null) {
            chooser.onReceiveValue(WebChromeClient.FileChooserParams.parseResult(res, data));
            chooser = null;
        } else {
            super.onActivityResult(req, res, data);
        }
    }

    @Override
    protected void onSaveInstanceState(Bundle out) {
        super.onSaveInstanceState(out);
        web.saveState(out);
    }

    @Override
    public void onBackPressed() {
        if (web.canGoBack()) web.goBack(); else super.onBackPressed();
    }
}
EOF
cd $P
gradle --no-daemon assembleDebug
mkdir -p out
cp app/build/outputs/apk/debug/app-debug.apk out/ShiaLibrary.apk
