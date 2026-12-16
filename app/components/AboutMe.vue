<script setup lang="ts"></script>

<template>
    <div>
        <div class="text-2xl sm:text-4xl text-center text-secondary mt-12 mb-6"><strong>ABOUT ME</strong></div>
        <arrow-down class=""></arrow-down>

        <PortraitEyeTracker />

        <arrow-down class=""></arrow-down>

        <div class="flex justify-center mt-4">
            <p class="text-gray text-lg sm:text-xl">
                Hi 👋🏼 I'm Aleks Trpkovski, a <strong>Software Engineer</strong> with nearly a decade of hands-on
                experience. I build web apps, mobile apps and AI tools that work well and are easy to use. I've led
                teams and designed large-scale projects across academic research, startups, digital agencies and large
                enterprise organisations.
            </p>
        </div>
        <div class="flex justify-center mt-4">
            <p class="text-gray text-lg sm:text-xl">
                I know <strong>JavaScript</strong> and <strong>TypeScript</strong> best, mostly with
                <strong>React</strong>, <strong>Vue</strong> and <strong>Node.js</strong>, and I use
                <strong>Python</strong> too. But now that I build with AI agents, I'm not tied to one language, so I
                pick what suits the project.
            </p>
        </div>
        <div class="flex justify-center mt-4">
            <p class="text-gray text-lg sm:text-xl">
                I'm excited about how <strong>AI</strong> is changing the way we build software. We don't write much
                code by hand anymore, and we spend more time deciding what to build, how it fits together, and whether
                it's good enough to ship. What I care about hasn't changed: software that's fast, intuitive and easy to
                use.
            </p>
        </div>
        <div class="flex justify-center mt-4">
            <p class="text-gray text-lg sm:text-xl">
                Outside of work, I enjoy building personal projects and writing articles about tech I'm passionate
                about—check them out <NuxtLink to="/articles" class="text-primary">here</NuxtLink> or explore my
                contributions to open source projects.
            </p>
        </div>
        <div class="flex justify-center mt-4">
            <p class="text-gray text-lg sm:text-xl">
                I also love mechanical keyboards ⌨️🔧, a hobby I picked up after COVID. I've built a collection of
                custom mechanical keyboards that I showcase in
                <NuxtLink to="/the-keyboard-lab" class="text-primary">the keyboard lab</NuxtLink>
                section of the website, where I share all the details of each build.
            </p>
        </div>
        <div class="flex justify-center mt-4">
            <p class="text-gray text-lg sm:text-xl">
                Landscape photography 📸 is another passion of mine, I enjoy capturing beautiful nature scenes to share
                with others. You can download free wallpapers of my photos from
                <NuxtLink
                    to="https://github.com/Suv4o/wallpaper-images"
                    target="_blank"
                    rel="noopener"
                    class="text-primary"
                >
                    this GitHub repo</NuxtLink
                >. Or visit the
                <NuxtLink to="/through-the-lens" class="text-primary">through the lens</NuxtLink>
                section on this website where I share my favourite shots with stories about how each photo was taken.
            </p>
        </div>
        <div class="flex justify-center mt-4">
            <p class="text-gray text-lg sm:text-xl">
                Whether I'm coding, taking photos, building mechanical keyboards or contributing to open source, I'm
                motivated by curiosity, quality work, and community.
            </p>
        </div>
        <arrow-down class="my-12"></arrow-down>
    </div>
</template>
