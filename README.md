# Pie chart
labels = ['معاملات رقمية', 'معاملات ورقية']
sizes = [95, 5]
colors = ['#4CAF50', '#F44336']

plt.pie(sizes, labels=labels, colors=colors, autopct='%1.1f%%', startangle=90)
plt.axis('equal')
plt.title('نسبة المعاملات الرقمية بعد تطبيق النظام')
plt.show()