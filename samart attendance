# attendance_app.py
# نظام حضور ذكي باستخدام QR Code والكاميرا، إدارة أعضاء، تصدير CSV

import streamlit as st
import pandas as pd
from datetime import datetime
import io
import numpy as np
import cv2
from PIL import Image
import qrcode
import time

# إعداد الصفحة
st.set_page_config(page_title="نظام الحضور الذكي", page_icon="📱", layout="wide")

# تنسيق CSS
st.markdown("""
<style>
    @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap');
    * { font-family: 'Cairo', sans-serif; }
    body { background: #0A0A14; color: #E0E0E0; }
    .stApp { background: #0A0A14; }
    .stButton > button { background: linear-gradient(135deg, #8A2BE2, #DA70D6) !important; color: white; border-radius: 25px; font-weight: 600; }
    .stTextInput input, .stSelectbox select { background: rgba(255,255,255,0.05) !important; border: 1px solid rgba(255,255,255,0.2) !important; color: white; border-radius: 10px; }
</style>
""", unsafe_allow_html=True)

# دوال QR
def generate_qr(data_str):
    qr = qrcode.QRCode(version=1, box_size=10, border=2)
    qr.add_data(data_str)
    qr.make(fit=True)
    return qr.make_image(fill_color="#8A2BE2", back_color="white")

def img_to_bytes(img):
    buf = io.BytesIO()
    img.save(buf, format="PNG")
    return buf.getvalue()

def detect_qr(image):
    arr = np.array(image.convert('RGB'))
    arr = cv2.cvtColor(arr, cv2.COLOR_RGB2BGR)
    detector = cv2.QRCodeDetector()
    data, bbox, _ = detector.detectAndDecode(arr)
    return data if bbox is not None else None

# بيانات مؤقتة
if 'members' not in st.session_state:
    st.session_state.members = pd.DataFrame({
        'الاسم': ['أليس', 'بوب', 'تشارلي'],
        'البريد': ['alice@demo.com', 'bob@demo.com', 'charlie@demo.com']
    })
if 'attendance' not in st.session_state:
    st.session_state.attendance = pd.DataFrame(columns=['العضو', 'التاريخ', 'الوقت'])

# الواجهة
st.markdown("<h1 style='text-align:center; color:#DA70D6;'>📱 نظام الحضور الذكي</h1>", unsafe_allow_html=True)
menu = st.radio("القائمة", ["توليد QR", "مسح الكاميرا", "الأعضاء", "سجل الحضور"], horizontal=True)

if menu == "توليد QR":
    names = st.session_state.members['الاسم'].tolist()
    if names:
        sel = st.selectbox("اختر عضواً", names)
        member = st.session_state.members[st.session_state.members['الاسم'] == sel].iloc[0]
        qr_img = generate_qr(member['البريد'])
        st.image(img_to_bytes(qr_img), caption=f"رمز QR لـ {sel}", width=200)
        st.markdown(f"**البريد**: {member['البريد']}")
    else:
        st.warning("لا يوجد أعضاء")

elif menu == "مسح الكاميرا":
    st.info("وجّه الكاميرا نحو رمز QR لتسجيل الحضور")
    pic = st.camera_input("التقط صورة")
    if pic:
        data = detect_qr(Image.open(pic))
        if data:
            email = data.strip()
            member = st.session_state.members[st.session_state.members['البريد'] == email]
            if not member.empty:
                now = datetime.now()
                new = pd.DataFrame([[member.iloc[0]['الاسم'], now.strftime('%Y-%m-%d'), now.strftime('%H:%M:%S')]],
                                   columns=st.session_state.attendance.columns)
                st.session_state.attendance = pd.concat([st.session_state.attendance, new], ignore_index=True)
                st.success(f"✅ تم تسجيل حضور {member.iloc[0]['الاسم']}")
                st.balloons()
                time.sleep(1)
                st.experimental_rerun()
            else:
                st.error("❌ البريد غير مسجل")
        else:
            st.warning("لم يتم التعرف على QR")

elif menu == "الأعضاء":
    with st.form("add"):
        n = st.text_input("الاسم")
        e = st.text_input("البريد")
        if st.form_submit_button("إضافة"):
            if n and e:
                st.session_state.members = pd.concat([st.session_state.members, pd.DataFrame([[n, e]], columns=st.session_state.members.columns)], ignore_index=True)
                st.success("تمت الإضافة")
                st.experimental_rerun()
    st.dataframe(st.session_state.members)

elif menu == "سجل الحضور":
    if not st.session_state.attendance.empty:
        st.dataframe(st.session_state.attendance.sort_values('التاريخ', ascending=False))
        st.download_button("تصدير CSV", st.session_state.attendance.to_csv(index=False).encode(), "attendance.csv")
    else:
        st.info("لا توجد سجلات")
