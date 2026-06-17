# habittrecker
my first habit trecker apps

import 'package:flutter/material.dart';
import 'add_habit_screen.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Habit Tracker',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.black),
      ),
      home: const MyHomePage(title: 'Habit Tracker'),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key, required this.title});

  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  late List<Map<String, dynamic>> habitCards;

  @override
  void initState() {
    super.initState();
    habitCards = [
      {
        'name': 'Drink Water',
        'progress': '1/3 Glasses',
        'progressValue': 0.33, // ✅ নতুন
        'streak': 3,
        'cardColor': Colors.green,
        'circleColor': Colors.red,
        'icon': Icons.water_drop,
      },
      {
        'name': 'Running',
        'progress': '1 Km',
        'progressValue': 0.20,
        'streak': 5,
        'cardColor': Colors.green.shade100,
        'circleColor': Colors.green,
        'icon': Icons.directions_run,
      },
      {
        'name': 'Reading',
        'progress': '10 Pages',
        'progressValue': 0.70,
        'streak': 7,
        'cardColor': Colors.blue.shade100,
        'circleColor': Colors.blue,
        'icon': Icons.menu_book,
      },
      {
        'name': 'Meditation',
        'progress': '10 min',
        'progressValue': 0.50,
        'streak': 2,
        'cardColor': Colors.yellow.shade100,
        'circleColor': Colors.orange,
        'icon': Icons.self_improvement,
      },
      {
        'name': 'Hasan',
        'progress': 'Flutter Developer',
        'progressValue': 1.0,
        'streak': 1,
        'cardColor': Colors.blueAccent,
        'circleColor': Colors.purple,
        'icon': Icons.code,
      },
    ];
  }

  void _deleteHabit(int index) {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text('Habit ডিলিট করবেন?'),
        content: Text('"${habitCards[index]['name']}" ডিলিট করতে চান?'),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('বাতিল'),
          ),
          TextButton(
            onPressed: () {
              setState(() {
                habitCards.removeAt(index);
              });
              Navigator.pop(context);
            },
            style: TextButton.styleFrom(foregroundColor: Colors.red),
            child: const Text('ডিলিট'),
          ),
        ],
      ),
    );
  }

  void _editHabit(int index) {
    final nameController =
    TextEditingController(text: habitCards[index]['name']);
    final progressController =
    TextEditingController(text: habitCards[index]['progress']);
    final streakController =
    TextEditingController(text: '${habitCards[index]['streak']}');
    // ✅ progressValue এর জন্য controller (0.0 - 1.0)
    final progressValueController = TextEditingController(
        text: '${habitCards[index]['progressValue']}');

    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text('Habit এডিট করুন'),
        content: SingleChildScrollView(
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              TextField(
                controller: nameController,
                decoration: const InputDecoration(
                  labelText: 'নাম',
                  border: OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 12),
              TextField(
                controller: progressController,
                decoration: const InputDecoration(
                  labelText: 'Progress (যেমন: 1/3 Glasses)',
                  border: OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 12),
              TextField(
                controller: streakController,
                decoration: const InputDecoration(
                  labelText: 'Streak (সংখ্যা)',
                  border: OutlineInputBorder(),
                ),
                keyboardType: TextInputType.number,
              ),
              const SizedBox(height: 12),
              // ✅ Progress Value ইনপুট
              TextField(
                controller: progressValueController,
                decoration: const InputDecoration(
                  labelText: 'Progress Value (0.0 থেকে 1.0)',
                  hintText: 'যেমন: 0.33 মানে ৩৩%',
                  border: OutlineInputBorder(),
                ),
                keyboardType:
                const TextInputType.numberWithOptions(decimal: true),
              ),
            ],
          ),
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('বাতিল'),
          ),
          TextButton(
            onPressed: () {
              final newStreak = int.tryParse(streakController.text);
              final newProgressValue =
              double.tryParse(progressValueController.text);

              if (nameController.text.trim().isEmpty ||
                  progressController.text.trim().isEmpty ||
                  newStreak == null ||
                  newProgressValue == null ||
                  newProgressValue < 0.0 ||
                  newProgressValue > 1.0) {
                // ✅ ভুল ইনপুট হলে error দেখাবে
                ScaffoldMessenger.of(context).showSnackBar(
                  const SnackBar(
                    content: Text(
                        'Progress Value অবশ্যই 0.0 থেকে 1.0 এর মধ্যে হতে হবে!'),
                    backgroundColor: Colors.red,
                  ),
                );
                return;
              }

              setState(() {
                habitCards[index]['name'] = nameController.text.trim();
                habitCards[index]['progress'] =
                    progressController.text.trim();
                habitCards[index]['streak'] = newStreak;
                habitCards[index]['progressValue'] = newProgressValue;
              });
              Navigator.pop(context);
            },
            style: TextButton.styleFrom(foregroundColor: Colors.blue),
            child: const Text('সেভ করুন'),
          ),
        ],
      ),
    );
  }

  Widget _buildHabitCard(int index) {
    return HabitCard(
      name: habitCards[index]['name'],
      progress: habitCards[index]['progress'],
      progressValue: habitCards[index]['progressValue'], // ✅ নতুন
      streak: habitCards[index]['streak'],
      cardColor: habitCards[index]['cardColor'],
      circleColor: habitCards[index]['circleColor'],
      icon: habitCards[index]['icon'],
      onDelete: () => _deleteHabit(index),
      onEdit: () => _editHabit(index),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.title),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () async {
          final newHabit = await Navigator.push(
            context,
            MaterialPageRoute(
              builder: (context) => const AddHabitScreen(),
            ),
          );
        },
        backgroundColor: Colors.red,
        child: const Icon(Icons.add),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: OrientationBuilder(
          builder: (context, orientation) {
            if (orientation == Orientation.portrait) {
              return ListView.separated(
                itemCount: habitCards.length,
                separatorBuilder: (_, __) => const SizedBox(height: 16),
                itemBuilder: (context, index) => _buildHabitCard(index),
              );
            }

            return GridView.builder(
              itemCount: habitCards.length,
              gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: 2,
                crossAxisSpacing: 16,
                mainAxisSpacing: 16,
                childAspectRatio: 3,
              ),
              itemBuilder: (context, index) => _buildHabitCard(index),
            );
          },
        ),
      ),
    );
  }
}

class HabitCard extends StatefulWidget {
  const HabitCard({
    super.key,
    required this.name,
    required this.progress,
    required this.progressValue, // ✅ নতুন
    required this.streak,
    required this.cardColor,
    required this.circleColor,
    required this.icon,
    required this.onDelete,
    required this.onEdit,
  });

  final String name;
  final String progress;
  final double progressValue; // ✅ নতুন
  final int streak;
  final Color cardColor;
  final Color circleColor;
  final IconData icon;
  final VoidCallback onDelete;
  final VoidCallback onEdit;

  @override
  State<HabitCard> createState() => _HabitCardState();
}

class _HabitCardState extends State<HabitCard> {
  bool isCompleted = false;

  @override
  Widget build(BuildContext context) {
    return Container(
      decoration: BoxDecoration(
        color: isCompleted ? Colors.grey.shade300 : widget.cardColor,
        borderRadius: BorderRadius.circular(12),
      ),
      padding: const EdgeInsets.all(16),
      child: Row(
        children: [
          Container(
            width: 50,
            height: 50,
            decoration: BoxDecoration(
              shape: BoxShape.circle,
              color: isCompleted ? Colors.grey : widget.circleColor,
            ),
            child: Icon(widget.icon, color: Colors.white),
          ),
          const SizedBox(width: 12),

          Expanded(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  widget.name,
                  style: TextStyle(
                    fontSize: 18,
                    fontWeight: FontWeight.bold,
                    decoration: isCompleted
                        ? TextDecoration.lineThrough
                        : TextDecoration.none,
                  ),
                ),
                const SizedBox(height: 4),
                Text(widget.progress),
                const SizedBox(height: 6),

                // ✅ Progress Bar
                Row(
                  children: [
                    Expanded(
                      child: LinearProgressIndicator(
                        value: isCompleted ? 1.0 : widget.progressValue,
                        backgroundColor: Colors.white38,
                        color: isCompleted
                            ? Colors.grey
                            : widget.circleColor,
                        minHeight: 6,
                        borderRadius: BorderRadius.circular(4),
                      ),
                    ),
                    const SizedBox(width: 8),
                    Text(
                      '${((isCompleted ? 1.0 : widget.progressValue) * 100).toInt()}%',
                      style: const TextStyle(
                        fontSize: 12,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                  ],
                ),
              ],
            ),
          ),

          Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Checkbox(
                value: isCompleted,
                onChanged: (value) {
                  setState(() {
                    isCompleted = value!;
                  });
                },
              ),
              Text(
                '${widget.streak}',
                style: const TextStyle(fontWeight: FontWeight.bold),
              ),
              const Text('Streak'),
            ],
          ),

          IconButton(
            onPressed: widget.onEdit,
            icon: const Icon(Icons.edit, color: Colors.blue),
            tooltip: 'এডিট করুন',
          ),

          IconButton(
            onPressed: widget.onDelete,
            icon: const Icon(Icons.delete, color: Colors.red),
            tooltip: 'ডিলিট করুন',
          ),
        ],
      ),
    );
  }
}
