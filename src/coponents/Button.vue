<script setup>
</script>

<template>
    <div class="p-8 bg-gray-100 min-h-screen space-y-6">

        <!-- Section 1 -->
        <div class="bg-white rounded-2xl shadow p-6 max-w-3xl">
            <h2 class="text-xl font-semibold mb-2">1. Buttons</h2>
            <p class="text-gray-500 mb-6">
                Reusable action styles for primary, secondary, outline, and disabled states.
            </p>

            <div class="flex gap-4">
                <button class="px-6 py-2 rounded-xl bg-blue-600 text-white">Primary</button>
                <button class="px-6 py-2 rounded-xl bg-gray-700 text-white">Secondary</button>
                <button class="px-6 py-2 rounded-xl border border-blue-500 text-blue-500">Outline</button>
                <button class="px-6 py-2 rounded-xl bg-gray-300 text-gray-500">Disabled</button>
            </div>
        </div>

        <!-- Section 2 -->
        <div class="bg-white rounded-2xl shadow p-6 max-w-3xl">
            <h2 class="text-xl font-semibold mb-2">2. Badges</h2>
            <p class="text-gray-500 mb-6">
                Small reusable labels for category, state, or status indication.
            </p>

            <div class="flex gap-4">
                <span class="px-4 py-1 rounded-full bg-green-100 text-green-700">Success</span>
                <span class="px-4 py-1 rounded-full bg-yellow-100 text-yellow-700">Warning</span>
                <span class="px-4 py-1 rounded-full bg-red-100 text-red-700">Error</span>
                <span class="px-4 py-1 rounded-full bg-gray-200 text-gray-700">Neutral</span>
            </div>
        </div>
        <!-- Section 3 -->
        <div class="bg-white rounded-2xl shadow p-6 max-w-3xl">

            <!-- Title -->
            <h2 class="text-xl font-semibold text-gray-800 mb-2">
                3. Alerts
            </h2>

            <!-- Description -->
            <p class="text-gray-500 mb-6">
                Reusable feedback messages for success, warning, and error states.
            </p>

            <!-- Alerts -->
            <div class="space-y-4">

                <!-- Success -->
                <div class="border border-green-300 bg-green-50 text-green-800 rounded-xl p-4">
                    <p class="font-semibold">Success Alert</p>
                    <p>Your profile has been updated successfully.</p>
                </div>

                <!-- Warning -->
                <div class="border border-yellow-300 bg-yellow-50 text-yellow-800 rounded-xl p-4">
                    <p class="font-semibold">Warning Alert</p>
                    <p>Please review the form before submitting.</p>
                </div>

                <!-- Error -->
                <div class="border border-red-300 bg-red-50 text-red-800 rounded-xl p-4">
                    <p class="font-semibold">Error Alert</p>
                    <p>Something went wrong. Please try again later.</p>
                </div>

            </div>
        </div>
        <!-- Section 4 -->
        <div class="bg-white rounded-2xl shadow p-6 max-w-3xl">

            <!-- Title -->
            <h2 class="text-xl font-semibold text-gray-800 mb-2">
                4. Form Controls
            </h2>

            <!-- Description -->
            <p class="text-gray-500 mb-6">
                Consistent form patterns with labels, helper text, and validation style.
            </p>

            <!-- Form -->
            <div class="space-y-5">

                <!-- Row -->
                <div class="grid grid-cols-2 gap-4">

                    <!-- Full Name -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">
                            Full Name
                        </label>
                        <input type="text" placeholder="Enter your full name"
                            class="w-full px-4 py-2 rounded-xl border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500" />
                        <p class="text-sm text-gray-500 mt-1">
                            Use a clear and complete student name.
                        </p>
                    </div>

                    <!-- Email -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">
                            Email Address
                        </label>
                        <input type="email" placeholder="Enter your email"
                            class="w-full px-4 py-2 rounded-xl border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500" />
                        <p class="text-sm text-gray-500 mt-1">
                            Example: student@mail.kmutt.ac.th
                        </p>
                    </div>

                </div>

                <!-- Role -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">
                        Role
                    </label>
                    <select
                        class="w-full px-4 py-2 rounded-xl border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500">
                        <option>Select your role</option>
                        <option>Student</option>
                        <option>Teacher</option>
                        <option>Admin</option>
                    </select>
                </div>

                <!-- Message -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">
                        Message
                    </label>
                    <textarea rows="4" placeholder="Write your message here"
                        class="w-full px-4 py-2 rounded-xl border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
                    <p class="text-sm text-red-500 mt-1">
                        This is an example of validation/helper text styling.
                    </p>
                </div>

                <!-- Button -->
                <button class="px-6 py-2 rounded-xl bg-blue-600 text-white hover:bg-blue-700 transition">
                    Submit Form
                </button>

            </div>

        </div>
        <!-- Section 5 -->
        <div class="bg-white rounded-2xl shadow p-6 max-w-5xl">

            <h2 class="text-xl font-semibold text-gray-800 mb-2">
                5. Cards
            </h2>

            <p class="text-gray-500 mb-6">
                Responsive card layout for reusable content blocks such as event, profile, or product cards.
            </p>

            <div class="grid grid-cols-3 gap-4">

                <!-- Card -->
                <div class="bg-gray-50 border border-gray-200 rounded-2xl p-4 space-y-3">
                    <div class="flex justify-between items-center">
                        <span class="px-3 py-1 text-xs rounded-full bg-blue-100 text-blue-600">New</span>
                        <span class="text-sm text-gray-400">Reusable</span>
                    </div>

                    <h3 class="font-semibold text-lg">Basic Card</h3>
                    <p class="text-gray-500 text-sm">
                        A simple reusable card for general content blocks in a dashboard or landing page.
                    </p>

                    <button class="px-4 py-2 border border-gray-300 rounded-lg text-sm hover:bg-gray-100">
                        View Details
                    </button>
                </div>

                <!-- Card 2 -->
                <div class="bg-gray-50 border border-gray-200 rounded-2xl p-4 space-y-3">
                    <div class="flex justify-between items-center">
                        <span class="px-3 py-1 text-xs rounded-full bg-blue-100 text-blue-600">Profile</span>
                        <span class="text-sm text-gray-400">Reusable</span>
                    </div>

                    <h3 class="font-semibold text-lg">Student Profile Card</h3>
                    <p class="text-gray-500 text-sm">
                        A profile summary card showing student status, program, and quick information.
                    </p>

                    <button class="px-4 py-2 border border-gray-300 rounded-lg text-sm hover:bg-gray-100">
                        View Details
                    </button>
                </div>

                <!-- Card 3 -->
                <div class="bg-gray-50 border border-gray-200 rounded-2xl p-4 space-y-3">
                    <div class="flex justify-between items-center">
                        <span class="px-3 py-1 text-xs rounded-full bg-blue-100 text-blue-600">Event</span>
                        <span class="text-sm text-gray-400">Reusable</span>
                    </div>

                    <h3 class="font-semibold text-lg">Event Card</h3>
                    <p class="text-gray-500 text-sm">
                        A reusable event component for workshops, seminars, or hackathon activities.
                    </p>

                    <button class="px-4 py-2 border border-gray-300 rounded-lg text-sm hover:bg-gray-100">
                        View Details
                    </button>
                </div>

            </div>
        </div>
        <!-- Section 6 -->
        <div class="bg-white rounded-2xl shadow p-6 max-w-5xl">

            <h2 class="text-xl font-semibold text-gray-800 mb-2">
                6. Responsive Layout Example
            </h2>

            <p class="text-gray-500 mb-6">
                A reusable section layout with content on the left and summary panel on the right.
            </p>

            <div class="grid grid-cols-3 gap-6">

                <!-- LEFT -->
                <div class="col-span-2 bg-gray-100 rounded-2xl p-6">
                    <h3 class="font-semibold text-lg mb-2">Main Content Area</h3>
                    <p class="text-gray-600 leading-relaxed">
                        This area can be used for dashboard content, a feature section, course details, or product
                        descriptions.
                        It demonstrates a simple reusable container pattern with consistent padding, rounded corners,
                        and spacing.
                    </p>
                </div>

                <!-- RIGHT (สำคัญมาก) -->
                <div class="bg-blue-600 text-white rounded-2xl p-6">

                    <h3 class="font-semibold text-lg mb-2">Summary Panel</h3>

                    <p class="text-blue-100 mb-6 leading-relaxed">
                        This panel can be reused for quick stats, announcements, or call-to-action content.
                    </p>

                    <!-- ❗ FIX จริง ๆ อยู่ตรงนี้ -->
                    <button class="px-5 py-2 bg-white text-blue-600 rounded-lg text-sm font-medium hover:bg-gray-100">
                        Learn More
                    </button>

                </div>

            </div>
        </div>
    </div>
</template>