import streamlit as st

# 1. 앱 제목 설정
st.title("🍿 영화관 세트 메뉴 조합기")

# 2. 기존 변수 유지
popcorn_options = ["기본", "카라멜", "어니언"]
drink_options = ["생수", "탄산음료"]

st.divider() # 화면 구분선

# 3. 제공해주신 코드를 활용한 전체 조합 출력
st.subheader("📋 전체 세트 메뉴 리스트")

# print() 대신 st.write()를 사용하여 웹 화면에 출력합니다.
for popcorn in popcorn_options:
    for drink in drink_options:
        st.write(f"세트메뉴: **{popcorn}** 팝콘, **{drink}**")

st.divider() # 화면 구분선

# 4. [보너스] 스트림릿 위젯을 활용한 상호작용 기능
st.subheader("👆 나만의 세트 메뉴 직접 고르기")

col1, col2 = st.columns(2) # 화면을 2단으로 나눔

with col1:
    # selectbox 위젯으로 팝콘 선택
    selected_popcorn = st.selectbox("팝콘을 선택하세요", popcorn_options)

with col2:
    # selectbox 위젯으로 음료 선택
    selected_drink = st.selectbox("음료를 선택하세요", drink_options)

# 선택된 결과 출력
st.success(f"✨ 완성된 나만의 세트메뉴: {selected_popcorn} 팝콘 + {selected_drink}")