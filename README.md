# dglunch

import streamlit as st

# 페이지 기본 설정
st.set_page_config(
    page_title="두근두근 급식실",
    page_icon="💗",
    layout="centered"
)

# 앱 제목
st.title("💗 두근두근 급식실")
st.subheader("12월 21일 (월) 점심 메뉴 🍚")

st.write("오늘의 급식 메뉴에 하트를 눌러 주세요!")

# 오늘의 급식 메뉴
menus = [
    "추가밥",
    "영양닭죽",
    "돈육메추리알조림",
    "오징어초무침",
    "동치미",
    "군고구마",
    "흰우유"
]

# 메뉴별 하트 수를 처음에 0으로 설정
if "hearts" not in st.session_state:
    st.session_state.hearts = {
        menu: 0 for menu in menus
    }

# 메뉴를 하나씩 화면에 표시
st.divider()

for i, menu in enumerate(menus):

    # 메뉴 이름과 하트 버튼을 같은 줄에 배치
    col1, col2 = st.columns([4, 1])

    with col1:
        st.write(f"🍽️ {menu}")

    with col2:
        # 버튼을 누르면 해당 메뉴의 하트 수 증가
        if st.button(
            f"❤️ {st.session_state.hearts[menu]}",
            key=f"heart_{i}"
        ):
            st.session_state.hearts[menu] += 1
            st.rerun()

    st.divider()

# 하트 현황 안내
st.markdown("### 💕 급식 인기 현황")

# 가장 많은 하트를 받은 메뉴 찾기
max_hearts = max(st.session_state.hearts.values())

if max_hearts > 0:
    popular_menus = [
        menu for menu, count in st.session_state.hearts.items()
        if count == max_hearts
    ]

    st.success(
        f"현재 인기 메뉴: {', '.join(popular_menus)} "
        f"({max_hearts} ❤️)"
    )
else:
    st.info("아직 하트를 누른 메뉴가 없어요. 첫 하트를 눌러 주세요! 💗")

st.caption("맛있는 점심 먹고 오늘도 행복한 하루 보내세요! 🌸")
