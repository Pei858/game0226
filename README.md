# game0226
import random
import time

# 客人年代與對應咖啡
orders = {
    "古代騎士": "黑咖啡",
    "未來機器人": "能量咖啡",
    "現代上班族": "拿鐵",
    "蒸汽龐克工程師": "機械摩卡",
    "外星旅人": "星塵特調"
}

score = 0
time_limit = 30  # 總遊戲時間（秒）
start_time = time.time()

print("☕ 歡迎來到《時空咖啡館》！")
print("在時間內輸入正確的咖啡名稱來招待客人！")
print("遊戲開始！\n")

while time.time() - start_time < time_limit:
    customer, correct_order = random.choice(list(orders.items()))
    
    print(f"{customer} 來了！他想要什麼？")
    answer = input("請輸入咖啡名稱：")
    
    if answer == correct_order:
        score += 10
        print("✅ 太棒了！客人很滿意！ +10分\n")
    else:
        print(f"❌ 做錯了！正確答案是 {correct_order}")
        print("時間被扣 3 秒！\n")
        start_time += 3  # 扣時間

print("⏰ 時間到！")
print(f"你的最終得分是：{score}")

if score >= 80:
    print("🌟 傳奇咖啡大師！")
elif score >= 40:
    print("✨ 優秀店長！")
else:
    print("☕ 還需要多練習喔！")
