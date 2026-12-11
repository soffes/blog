# frozen_string_literal: true

EDITOR = "code"

PUBLISHED_DIRECTORY = "published"
THUMBNAIL_DIRECTORY = "tmp/thumbnails"
RESIZE_TOOL = File.expand_path("tools/resize.swift", __dir__)

# Widths the site's `srcset` references. Keep in sync with `IMAGE_WIDTHS` in
# soff.es `_plugins/hooks/process_images.rb`.
THUMBNAIL_WIDTHS = [1024, 512, 256].freeze

# Longest edge for images imported from the camera.
IMPORT_DIMENSION = 2048

# Variant filenames are stable, so they can be cached indefinitely.
CACHE_CONTROL = "public, max-age=31536000, immutable"

desc "Create a new post"
task :new do
  # Get title
  unless (title = ARGV[1].to_s) && !title.empty?
    abort "\nUsage:\n\n    $ rake new 'My Great Title'\n\n"
  end

  # Get date
  date = Time.now.strftime("%Y-%m-%d")

  # Calculate slug
  slug = title.downcase.strip.tr(" ", "-").gsub(/[^\w-]/, "")

  # Check slug
  Dir["published/*"].each do |published|
    if published.sub(%r{^published/\d{4}-\d{2}-\d{2}-}, "") == slug
      abort "\nError: '#{slug}' is already in use.\n\nPick a different title.\n\n"
    end
  end

  # Create directory
  dir = "published/#{date}-#{slug}"
  system "mkdir #{dir}"

  # Create markdown file
  path = "#{dir}/#{slug}.md"
  File.write(path, "# #{title}\n\n")

  # Open in editor
  _open path
end

desc "Edit the most recent post"
task :recent do
  _open Dir["published/**/*.md"].last
end

namespace :lint do
  desc "Lint Markdown"
  task :markdown do
    sh "bundle exec mdl -i published"
  end

  desc "Lint Ruby"
  task :ruby do
    sh "bundle exec standardrb"
  end

  desc "Lint YAML"
  task :yaml do
    if `which yamllint`.chomp.empty?
      abort "yamllint is not installed. Install it with `pip3 install yamllint`."
    end

    sh "yamllint -c .yamllint.yml ."
  end

  desc "Lint posts"
  task :posts do
    require "nokogiri"
    require "redcarpet"
    require "yaml"

    errors = []

    # Loop through post directories
    (Dir["published/*"] + Dir["archive/*/*"] + Dir["drafts/*"]).each do |directory|
      next unless File.directory?(directory)

      # Read the markdown before chdir, so the path stays relative to the repo.
      used_images = _used_images(directory)
      if used_images.nil?
        errors << "error: #{File.join(directory, _markdown_name(directory))}: Post is missing"
        next
      end

      Dir.chdir(directory) do
        # Find images on disk
        disk_images = Dir["*.{png,jpg,svg}"]

        # Add errors for unused images
        (disk_images - used_images).each do |image|
          errors << "error: #{File.join(directory, image)}: Image is unused"
        end

        # Add errors for missing images
        (used_images - disk_images).each do |image|
          errors << "error: #{File.join(directory, image)}: Image is missing"
        end
      end
    end

    exit(0) if errors.empty?

    errors.each do |error|
      puts error
    end

    exit(1)
  end
end

desc "Run all linters"
task lint: %i[lint:markdown lint:ruby lint:yaml lint:posts]

# Resize a folder of images to a maximum size, preserving HDR gain maps.
desc "Convert images"
task :convert_images, %i[input output] do |task, args|
  require "fileutils"

  _require_swift

  unless (input_directory = args[:input]) && (output_directory = args[:output])
    puts 'Usage: rake "convert_images[path/to/input, path/to/output]"'
    exit 1
  end

  input_directory = File.expand_path(input_directory)
  output_directory = File.expand_path(output_directory)
  FileUtils.mkdir_p(output_directory)

  # Loop through all files in input directory. This assumes they are all images.
  Dir[File.join(input_directory, "*")].sort.each do |input|
    # Construct output path. Specifying `jpg` as the extension will cause them to be converted while resizing.
    output = File.join(output_directory, Pathname(input).sub_ext(".jpg").basename.to_s)

    # Skip if it already exists
    next if File.exist?(output)
    next unless _resize(input, output, IMPORT_DIMENSION)

    puts File.basename(output)
  end
end

# The editor works from a folder of full-size exports and the finished post
# references only some of them, so pull across exactly what's used.
desc "Copy the images a post uses out of a source directory, resized"
task :import, %i[post source] do |task, args|
  require "fileutils"

  unless (post = args[:post]) && (source = args[:source])
    abort %(Usage: rake "import[2025-12-31-2025, ~/Desktop/exports]")
  end

  # Accept either a slug or a path.
  directory = File.directory?(post) ? post : File.join(PUBLISHED_DIRECTORY, post)
  abort "No post directory at `#{directory}`." unless File.directory?(directory)

  source = File.expand_path(source)
  abort "No source directory at `#{source}`." unless File.directory?(source)

  used = _used_images(directory)
  abort "Couldn't find the markdown in `#{directory}`." if used.nil?

  _require_swift

  copied = 0
  present = 0
  missing = []

  used.sort.each do |name|
    output = File.join(directory, name)

    if File.exist?(output)
      present += 1
      next
    end

    input = _find_source(source, name)
    if input.nil?
      missing << name
      next
    end

    # resize.swift only writes JPEG, so anything else is copied as it is.
    if File.extname(name).match?(/\.jpe?g\z/i)
      next unless _resize(input, output, IMPORT_DIMENSION)
    else
      FileUtils.cp(input, output)
    end

    copied += 1
    puts name
  end

  missing.each { |name| puts "error: #{name}: not found in #{source}" }
  puts "#{copied} copied, #{present} already there, #{missing.count} missing"

  exit(1) unless missing.empty?
end

desc "Generate the image sizes the site references"
task :thumbnails do
  require "fileutils"

  _require_swift

  generated = 0
  expected = {}

  # Limit to one post while working on it, e.g. `POST=2025-12-31-2025 rake thumbnails`
  only = ENV["POST"].to_s

  Dir[File.join(PUBLISHED_DIRECTORY, only.empty? ? "*" : only)].sort.each do |post_directory|
    next unless File.directory?(post_directory)

    post = File.basename(post_directory)
    output_directory = File.join(THUMBNAIL_DIRECTORY, post)

    Dir[File.join(post_directory, "*.{jpg,jpeg,JPG,JPEG}")].sort.each do |input|
      name = Pathname(input).basename.sub_ext("").to_s
      wanted = expected[output_directory] ||= []
      FileUtils.mkdir_p(output_directory)

      # The original, then every width the site's `srcset` asks for
      [nil, *THUMBNAIL_WIDTHS].each do |width|
        basename = width ? "#{name}-#{width}.jpg" : "#{name}.jpg"
        wanted << basename

        output = File.join(output_directory, basename)
        next if File.exist?(output)

        if width
          next unless _resize(input, output, width)
        else
          FileUtils.cp(input, output)
        end

        generated += 1
        puts File.join(post, basename)
      end
    end
  end

  removed = _remove_stale_thumbnails(expected, only)
  puts "#{generated} generated, #{removed} removed"
end

desc "Generate thumbnails and upload them to S3"
task publish: :thumbnails do
  if `which aws`.chomp.empty?
    abort "The AWS CLI is not installed. Install it with `brew install awscli`."
  end

  bucket = ENV["S3_BUCKET"].to_s
  if bucket.empty?
    abort "Set S3_BUCKET to the bucket the CDN serves, e.g. `S3_BUCKET=example rake publish`."
  end

  # Deliberately no `--delete`. Removing live images should never be a side
  # effect of a local state mistake.
  arguments = ["s3", "sync", THUMBNAIL_DIRECTORY, "s3://#{bucket}/", "--cache-control", CACHE_CONTROL]
  arguments << "--dryrun" unless ENV["DRY_RUN"].to_s.empty?

  sh "aws", *arguments
end

private

# The markdown file inside `published/2025-12-31-2025` is `2025.md`.
def _markdown_name(directory)
  File.basename(directory).sub(/^\d{4}-\d{2}-\d{2}-(.*)$/, '\\1.md')
end

# Every local image a post references, from the body and the front matter.
# Returns nil when the post's markdown is missing.
def _used_images(directory)
  require "nokogiri"
  require "redcarpet"
  require "yaml"

  path = File.join(directory, _markdown_name(directory))
  return nil unless File.exist?(path)

  markdown = File.read(path, encoding: "UTF-8")
  html = Redcarpet::Markdown.new(Redcarpet::Render::HTML).render(markdown)
  used = Nokogiri::HTML(html).css("img").map { |image| image["src"] }

  # Find front matter image
  sections = markdown.split("---\n")
  if sections.length >= 3
    begin
      used << YAML.parse(sections[1]).to_ruby["cover_image"]
    rescue
      # Ignore front matter parse errors since this is a really bad way to parse front matter.
    end
  end

  # Filter to relative images
  used.filter { |u| u && u.match(/https?:\/\//).nil? }
end

# Tolerate the export carrying a different extension than the post asks for.
def _find_source(source, name)
  exact = File.join(source, name)
  return exact if File.exist?(exact)

  Dir[File.join(source, "#{File.basename(name, ".*")}.*")]
    .find { |path| path.match?(/\.(jpe?g|png|heic|tiff?)\z/i) }
end

def _require_swift
  return unless `which swift`.chomp.empty?

  abort "Swift is not installed. Install Xcode or the Command Line Tools."
end

def _resize(input, output, dimension)
  log = `#{RESIZE_TOOL} "#{input}" "#{output}" #{dimension}`
  return true if $?.success?

  puts "error: #{output}: could not resize"
  puts log
  false
end

# Thumbnails whose source image is gone would otherwise linger and get uploaded.
def _remove_stale_thumbnails(expected, only = "")
  removed = 0

  Dir[File.join(THUMBNAIL_DIRECTORY, only.empty? ? "*" : only)].sort.each do |directory|
    next unless File.directory?(directory)

    wanted = expected[directory]

    Dir[File.join(directory, "*")].sort.each do |path|
      next if wanted&.include?(File.basename(path))

      File.delete(path)
      removed += 1
      puts "removed #{path}"
    end

    Dir.rmdir(directory) if Dir.empty?(directory)
  end

  removed
end

def _open(path)
  editor = `which #{EDITOR}`.empty? ? "$EDITOR" : EDITOR
  system "#{editor} '#{File.expand_path(path)}'"
end
