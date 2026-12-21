---
layout: post
title: "How to Test Risky Feature Branches in Production Without Breaking Everything"
date: 2026-12-19
description: "How to test risky feature branches in production with experiment pods, limiting the blast radius of untested changes, and Expo, an open-source Kubernetes controller that automates the pattern."
tags: [kubernetes, kubernetes-operator, deployment, canary-deployment, argo-rollouts, blast-radius, release-engineering, testing-in-production, risk-management, experimentation, open-source]
---
![Experiment Pods in Kubernetes]({{ '/assets/experiment-pods-banner.jpg' | relative_url }})

**How to stop letting untested branches reach every production pod at once.**

During application migrations to the cloud, a pattern repeats itself across
companies. A developer tests a change locally, runs it through staging, watches
everything pass, and merges. Then production breaks. Not because the code is
obviously wrong, but because production traffic is not staging traffic. Real
users retry. Real users hit the same row at the same millisecond. Real load
arrives in bursts that no synthetic test reproduces. The race condition or the
edge case was always there; it just needed the right pattern of requests to
surface.

I have watched this happen at more than one company, and I have been the person
merging the branch more than once. It is a humbling experience, and it is the
reason I started using the approach described here. It is not clever, and it
started life as Helm templates rather than a product. It has saved me from more
than a few bad afternoons. The version below is the one that has held up in
practice across multiple teams and clusters.

Since that first version, I have turned the pattern into a Kubernetes controller
called `Expo`, and then published it as a generic open-source component. The
last section covers that.

Let me walk through it.

## The basic move

Normally, when you want to test a branch in a cluster, you build an image from
the branch and deploy it. If you deploy it into the existing Deployment, you get
a rolling update, and rolling updates do not give you a dial. They give you a
countdown. Once the new ReplicaSet starts scaling up, every pod is going to run
the new code eventually, and if the code is bad, every user is going to feel it.
There is no "oops, stop" button that works faster than Kubernetes.

So instead of doing that, create a second Deployment. It lives next to the
production one. It has its own name, its own replica count, and its own image.
The production Deployment is not touched. The production Service does not select
the experiment pods, so no user traffic reaches them unless you explicitly want
it to.

Once it is running, the experiment pods sit alongside the production pods in the
same namespace. The only difference is labels, which is what makes them easy to
find and filter:

```
$ kubectl get pods -l app.kubernetes.io/name=my-app -L experiment-name
NAME                              READY   STATUS    RESTARTS   AGE      EXPERIMENT-NAME
my-app-5c6d7b9f8-4hjzt            1/1     Running   0          2d4h
my-app-5c6d7b9f8-w9rqn            1/1     Running   0          2d4h
experiment-feature-payment-b2kxr  1/1     Running   0          3h12m    feature-payment-retry
experiment-feature-payment-m7pvq  1/1     Running   0          3h12m    feature-payment-retry
```

The production pods have empty `EXPERIMENT-NAME` columns. The two experiment
pods come from a Deployment named `experiment-feature-payment` and carry the
labels the Service and cleanup logic rely on.

That is the whole idea. Everything else in this article is detail about how to
make that second Deployment easy to declare, easy to find, and easy to remove.
And also, as we will see later, easy to delete when someone forgets about it for
six months. (Oh, there is always someone. Sometimes it is me.)

![Experiments Deployments]({{ '/assets/experiment-pods.jpg' | relative_url }})

## A directory of specs, not one big file

My first version of this used a single YAML file with a list of experiments.
That worked for about a month. Then two teams wanted to add experiments in the
same week, both edited the same file, and the merge conflict took longer to
resolve than either experiment took to write. I have learned to read that as a
sign from the universe.

So I split it up. Now there is a directory called `experiments/` in the
application repo. There is a `globals.yaml` at the root for things that apply to
everything, and then any number of spec files next to it. Each spec file can
hold one experiment or several. Helm reads the whole directory.

The globals file looks like this:

```yaml
# experiments/globals.yaml
registry: ghcr.io/your-org/your-app
defaultReplicas: 1
containerPort: 8080
traffic: none
trafficPercent: 10
clusters:
  - staging-eu
  - staging-us
```

And a spec file:

```yaml
# experiments/checkout-v2.yaml
experiments:
  - name: feature-checkout-v2
    branch: feature/checkout-v2
    replicas: 2
    enabled: true
```

Or, if a team is running a few things at once:

```yaml
# experiments/payments-sprint.yaml
experiments:
  - name: feature-payment-retry
    branch: feature/payment-retry
    replicas: 2
    traffic: split
    trafficPercent: 5
    clusters:
      - staging-eu
    enabled: true

  - name: feature-payment-idempotency
    branch: feature/payment-idempotency
    tag: feature-payment-idempotency-abc1234
    replicas: 1
    traffic: none
    enabled: true
```

This layout maps to how teams actually work. One team owns one file. When a
sprint ends, the file gets deleted. There is no central list to update and no
merge conflict with whoever else is running experiments that week. The practical
benefit for a team lead is that experiment ownership is visible in file
ownership, and retiring an experiment is a single file deletion rather than a
coordinated edit across three repos and a wiki page.

## Getting Helm to read the directory

This is the part that took me the longest to get right, so I will be specific.
Helm templates cannot just read a directory off disk the way a script would.
What you have is `.Files.Glob`, which gives you files that were packaged into
the chart. So the `experiments/` directory has to live inside the chart
directory, or be copied in during packaging.

Here is the helper I use. It reads globals first, then walks every other YAML
file and flattens the experiments:

{% raw %}
```yaml
{{- define "experiment.loadAll" -}}
{{- $root := . -}}
{{- $globals := dict -}}
{{- if $root.Files.Get "experiments/globals.yaml" -}}
  {{- $globals = $root.Files.Get "experiments/globals.yaml" | fromYaml -}}
{{- end -}}
{{- $all := list -}}
{{- range $path, $_ := $root.Files.Glob "experiments/*.yaml" -}}
  {{- if ne $path "experiments/globals.yaml" -}}
    {{- $doc := $root.Files.Get $path | fromYaml -}}
    {{- range $exp := ($doc.experiments | default list) -}}
      {{- $merged := merge (dict) $exp $globals -}}
      {{- $merged = set $merged "source" $path -}}
      {{- $all = append $all $merged -}}
    {{- end -}}
  {{- end -}}
{{- end -}}
{{- toYaml $all -}}
{{- end -}}
```
{% endraw %}

A few things are worth flagging, because I have been bitten by all of them at
various points.

First, the `if ne $path "experiments/globals.yaml"` guard. Without it, the
globals file gets read a second time as if it were a spec file, and since it has
no `experiments` key, you get an empty list and a confusing error somewhere
downstream. I spent an embarrassing amount of time on this one. Add the guard
and add a comment, because the next person will wonder why it is there.

Second, the `merge` call. Helm's `merge` is a deep merge and the first argument
wins. So `merge (dict) $exp $globals` means the experiment's fields override the
globals. That is what you want, but it is easy to get backwards, and if you get
it backwards the globals silently win and your per-experiment overrides do
nothing. I have done this. Test it.

Third, `merge` replaces lists rather than appending. If globals has a `clusters`
list and an experiment has its own, the experiment's list wins entirely. For
clusters that is what I want. If you ever need append semantics, you need to
write that yourself, and you will need to be more patient than I usually am.

One more detail: the `set $merged "source" $path` line. That attaches the spec
file path to each experiment so I can put it in a label later. When I am looking
at a Deployment called `experiment-feature-payment-retry` and I cannot remember
which file declared it, that label tells me. Small thing, but it has saved me a
few searches during incident review, which is exactly when you do not want to be
grepping.

## The image convention

After getting tired of writing the image field in every spec, I changed it so
the chart derives it. Branch name, slash replaced with dash, combined with the
registry from globals. A branch called `feature/checkout-v2` becomes:

```
ghcr.io/your-org/your-app:feature-checkout-v2
```

The helper:

{% raw %}
```yaml
{{- define "experiment.image" -}}
{{- $registry := .experiment.registry | default .root.Values.registry -}}
{{- $branch := .experiment.branch | replace "/" "-" -}}
{{- $tag := .experiment.tag | default $branch -}}
{{- printf "%s:%s" $registry $tag -}}
{{- end -}}
```
{% endraw %}

And in the template:

{% raw %}
```yaml
image: {{ .image | default (include "experiment.image" (dict "root" $ "experiment" .)) }}
```
{% endraw %}

The `default` matters. If someone sets an explicit `image` in the spec, that
wins. I use that for pinning a commit SHA when I want reproducibility, because
the branch tag moves and the SHA tag does not. My CI builds both.

Speaking of CI, the pipeline has to produce images that match this convention or
the whole thing falls apart. Mine builds on pushes to `feature/**` and tags with
the branch name with slashes replaced. If your pipeline also tags with the SHA,
add a `tag` field to the spec and the helper will use it. There is a certain
satisfaction in watching a convention work exactly as designed, and it is
roughly offset by the frustration of the day the pipeline starts tagging with
the full ref instead of the branch name and nobody notices for a week.

## Where the experiment runs

I work with a few clusters now, and early on I made a mistake: I set up an
experiment in staging and forgot that the same Helm release was also installed
in production. Nothing broke, because the traffic mode was `none`, but it was a
bad habit. So I added a `clusters` list.

The idea is simple. The chart takes a `clusterName` value. Each experiment has
an optional `clusters` list. If the list is empty, the experiment deploys
everywhere the chart is installed. If it is non-empty, the experiment only
renders on clusters whose name is in the list. Globals can set a default list,
and a spec can override it.

The filtering is just:

{% raw %}
```yaml
{{- range $exp := (include "experiment.loadAll" . | fromYamlArray) }}
{{- $targets := $exp.clusters | default list }}
{{- $matches := or (eq (len $targets) 0) (has $.Values.clusterName $targets) }}
{{- if and $exp.enabled $matches }}
...
```
{% endraw %}

One warning. Cluster names have to match exactly. If you type `staging-eu` in
the spec and your values file says `staging-eu-1`, the experiment just does not
render and you get no error. I have spent an hour looking for a Deployment that
was never going to exist, and I would like to spare you that particular joy. Now
I have a CI check that validates every cluster name in every spec against a
known list. You should too. Same goes for duplicate experiment names across
files, which produce duplicate Deployments and a Helm error that is not very
helpful.

If you run a separate Helm release per cluster, you can pass `--set
clusterName=...` at install time and the same logic works. I have done it both
ways and I do not have a strong preference. The single-release-per-cluster
version is a bit simpler to reason about because there is one upgrade command,
and I am a fan of anything that reduces the number of commands I have to
remember at 2 AM.

## ConfigMaps: letting experiments override their environment

The image and the replica count are the obvious things an experiment needs. The
less obvious thing is configuration. A branch often needs different environment
variables, a different feature flag default, or a different log level. The
experiment pods need their own ConfigMap, and that ConfigMap needs to either
override or extend the default one that production uses.

The simplest way to handle this is to let each experiment declare its own
ConfigMap data inline in the spec, and have the chart render a ConfigMap
alongside the Deployment. The experiment's ConfigMap can be mounted as an
additional source, or the Deployment can reference it directly, depending on how
the application reads its configuration.

A spec entry with its own ConfigMap looks like this:

```yaml
# experiments/checkout-v2.yaml
experiments:
  - name: feature-checkout-v2
    branch: feature/checkout-v2
    replicas: 2
    configMap:
      FEATURE_CHECKOUT_V2: "true"
      LOG_LEVEL: "debug"
      PAYMENT_TIMEOUT_MS: "5000"
    enabled: true
```

The template renders a ConfigMap with the experiment's name, gated by the same
condition as the Deployment:

{% raw %}
```yaml
{{- if and $exp.enabled $matches }}
{{- if $exp.configMap }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: experiment-{{ $exp.name }}-config
  labels:
    app.kubernetes.io/name: {{ $.Chart.Name }}
    experiment: "true"
    experiment-name: {{ $exp.name }}
data:
{{- range $key, $value := $exp.configMap }}
  {{ $key }}: {{ $value | quote }}
{{- end }}
---
{{- end }}
```
{% endraw %}

And the Deployment mounts it. There are two patterns here, and the choice
depends on whether the experiment ConfigMap is meant to **replace** the default
or **add to** it.

**Replacing the default.** If the experiment ConfigMap is the only source of
configuration, the Deployment mounts just that one. This is the simpler case.
The production Deployment mounts `my-app-config`, and the experiment Deployment
mounts `experiment-feature-checkout-v2-config`. The experiment is completely
isolated from production configuration, which is usually what you want when the
branch changes how configuration is parsed.

**Adding to the default.** If the experiment only needs to override a few keys
while inheriting the rest, mount both. The production ConfigMap goes in first,
and the experiment ConfigMap goes in second. Kubernetes mounts them as separate
directories, so the application needs to know to read both, or you use an init
container to merge them into a single directory. The merge approach is more work
but gives you the closest thing to "override these keys, inherit everything
else."

The init-container merge looks like this:

```yaml
initContainers:
  - name: merge-config
    image: busybox
    command:
      - sh
      - -c
      - |
        cp /default-config/* /merged-config/ 2>/dev/null || true
        cp /experiment-config/* /merged-config/ 2>/dev/null || true
    volumeMounts:
      - name: default-config
        mountPath: /default-config
      - name: experiment-config
        mountPath: /experiment-config
      - name: merged-config
        mountPath: /merged-config
```

Then the main container mounts `merged-config` at the application's config path.
The experiment's keys win because they are copied second. This is not elegant,
but it is predictable, and predictable beats elegant when you are debugging at 2
AM.

One thing to watch: ConfigMaps are immutable by default in some clusters, or at
least treated that way by convention. If the experiment's ConfigMap changes, the
pods need to restart to pick up the new values. The Helm upgrade will update the
ConfigMap, but the running pods will not see it unless something triggers a
rollout. You can add a checksum annotation to the pod template that includes the
ConfigMap content, so a ConfigMap change causes a new ReplicaSet. This is the
same trick people use for production ConfigMaps, and it applies here too.

A note on secrets. This pattern handles ConfigMaps, not Secrets. If an
experiment needs different secrets, that is a separate problem, and I would
argue it is a problem you should not solve with experiment pods. Secrets should
not be duplicated across experiment specs. If the branch needs a different
database credential, point it at a staging database with its own secret, not at
a copy of the production secret with different values.

## The traffic dial

This is the piece I added later, and it is the piece that turns this from "a
deployment I can look at" into "a deployment I can actually use to answer the
question of whether a branch is safe under real traffic."

The `traffic` field takes three values.

### `none` (the default)

Experiment pods have `experiment: "true"` and the production Service does not
select them. No user traffic. You validate by reading logs, scraping metrics off
the pods directly, running probes. This is where every experiment starts.

I want to be clear about something here: `none` is the right default and most
experiments never leave it. A lot of bugs show up in logs and metrics without
any user ever being involved. If you find yourself reaching for `split` on every
experiment, you are probably being less careful than you could be.

### `all`

Experiment pods join the production Service endpoint pool. Requests get load
balanced across stable and experiment pods together. Two stable replicas plus
two experiment replicas means roughly half of production traffic hits the
branch. That is a lot of traffic. I have used `all` maybe three times, always in
staging first, and always for something where I genuinely wanted a parallel run.
It is a mode that makes people nervous, and it should.

### `split`

This is the manual canary. Experiment pods get their own Service, and a canary
Ingress splits traffic between the production Service and the experiment Service
by weight. The weight comes from `trafficPercent`, which I default to 10 and
validate in CI to make sure it is a number between 0 and 100.

Here is what the split-mode resources look like, gated together with the
Deployment:

{% raw %}
```yaml
{{- if and $exp.enabled $matches }}
{{- $traffic := $exp.traffic | default "none" }}
{{- if eq $traffic "split" }}
apiVersion: v1
kind: Service
metadata:
  name: experiment-{{ $exp.name }}-svc
  labels:
    app.kubernetes.io/name: {{ $.Chart.Name }}
    experiment: "true"
    experiment-name: {{ $exp.name }}
spec:
  selector:
    app.kubernetes.io/name: {{ $.Chart.Name }}
    experiment: "true"
    experiment-name: {{ $exp.name }}
  ports:
    - port: {{ $exp.containerPort | default $.Values.containerPort | default 8080 }}
      targetPort: {{ $exp.containerPort | default $.Values.containerPort | default 8080 }}
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: experiment-{{ $exp.name }}-canary
  annotations:
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "{{ $exp.trafficPercent | default 10 }}"
spec:
  rules:
    - host: {{ $exp.host | default $.Values.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: experiment-{{ $exp.name }}-svc
                port:
                  number: {{ $exp.containerPort | default $.Values.containerPort | default 8080 }}
{{- end }}
{{- end }}
{{- end }}
```
{% endraw %}

A thing I learned the hard way: most ingress controllers only support one canary
Ingress per host. If you have two experiments in `split` mode on the same host,
they fight, and the behavior is not obvious. So either allow one split
experiment per host at a time, or give each one a `host` field and its own
hostname. I usually just allow one. If you have a service mesh, the equivalent
is a VirtualService or HTTPRoute with weighted splits, and the same template
shape applies, just a different resource.

One more detail on split mode. The experiment pods need to pass the same
readiness probe as production, or the Service will route to them before the
branch code is serving. I pull the probe config from the same values the
production Deployment uses. If a branch changes the health endpoint, I want to
know before the experiment gets any traffic, not after.

I also want to mention the outbound problem, because it is the one place this
pattern does not help. Experiment pods can still call databases, queues, and
external APIs. A bad branch can write bad data whether or not it gets user
traffic. The traffic dial controls request blast radius, not data blast radius.
If an experiment touches shared state, point it at a staging database or gate
writes behind a feature flag. I have seen an experiment write a bunch of junk
rows into a shared table and it was not a fun cleanup. The lesson was memorable.
The table is still there.

## How this differs from Argo Rollouts

This is the section where I have to be careful, because Argo Rollouts is a good
tool and I do not want to strawman it. But there are two specific mismatches
between Argo Rollouts and the problem this pattern solves, and one of them is a
hard limitation.

### StatefulSets

Argo Rollouts, as of the current stable release, only supports Deployment
workload types. The controller is tightly coupled to ReplicaSets, and
ReplicaSets are a Deployment concept . StatefulSets do not use ReplicaSets; they
manage pods directly through ordinal identity and the partition field. The Argo
Rollouts documentation and the community proposal for StatefulSet support both
confirm this: StatefulSet support is an **alpha feature** that requires the
RolloutPlugin API and a separate plugin controller, and it is explicitly
described as unreleased and subject to change . The plugin mechanism leverages
the StatefulSet `partition` field to update a percentage of pods, not a
percentage of traffic, which is a meaningfully different model than what Argo
Rollouts does for Deployments .

So the claim in the question is accurate: Argo Rollouts does not support
StatefulSets in its stable, generally available form. It supports Deployments,
and StatefulSet support is a plugin-based alpha. If your application is a
StatefulSet—and during cloud migrations, a surprising number of them are—Argo
Rollouts is not the tool for the job today.

The experiment-pod pattern works for StatefulSets with the same spec directory
and the same gating condition. The rendered kind changes, and the ordinal naming
means experiment pods are called `experiment-myfeature-0` and
`experiment-myfeature-1`, but the rest is identical. There is no plugin to
install and no alpha API to opt into.

### Branch-per-developer, not branch-per-release

This is the more important difference, and it is architectural rather than a
feature gap.

Argo Rollouts is built around a **Rollout resource that represents a single
service's progression from one version to the next**. You have a stable
ReplicaSet and a canary ReplicaSet, and the controller manages the transition
between them. The Rollout spec has one `template` field, and that template
points at one image. When you update the image, the rollout begins. The
controller assumes there is a "current stable" and a "new candidate," and it is
managing the handoff from one to the other.

That model fits a release process where a team promotes a single branch—usually
`main`—through environments. It does not fit a process where three developers
are working on three different feature branches and want all three running as
experiments in the same cluster at the same time.

To run three branches as Argo Rollouts, you would need three separate Rollout
resources, each with its own stable and canary services, each with its own
traffic routing configuration, and each competing for the same ingress or mesh
resources. Most ingress controllers only support one canary per host, as noted
earlier. The Rollout model does not have a concept of "this is an experiment
that is not a promotion candidate." Every Rollout is a promotion candidate by
definition.

The experiment-pod pattern is built for **parallel, non-promotional
experiments**. Each spec entry is independent. There is no stable/canary pair.
There is no promotion. The experiment either runs or it does not. Multiple
developers can have multiple experiments running simultaneously, each on its own
branch, each with its own replica count, each with its own traffic mode. The
only shared resource is the ingress host, and the pattern handles that by
allowing only one `split` experiment per host at a time, or by giving each
experiment its own hostname.

There is a nuance worth mentioning. Some teams have built branch-level canary
workflows on top of Argo Rollouts—iFood's "Canary on Branch" is a published
example, where a canary can start directly from a feature branch without merging
to main first . That is a real capability, and it is impressive. But it is a
layer built on top of Argo Rollouts by a company with the engineering resources
to build that layer. It is not out-of-the-box Argo Rollouts behavior, and it
still assumes a one-at-a-time promotion model rather than a
many-parallel-experiments model. The experiment-pod pattern is simpler because
it does not try to promote anything. It just runs the branch and lets you look
at it.

### What Argo Rollouts does better

I want to be fair here. Argo Rollouts does automated metric analysis and
automatic rollback in a way that this pattern does not. If your goal is "route
5% of traffic to the new version and roll back automatically if error rates
spike," Argo Rollouts is the right tool. The experiment-pod pattern requires a
human to watch the graphs and decide. That is a feature for teams that want a
person in the loop, and a limitation for teams that want automation.

The two approaches complement each other. I have used experiment pods in `none`
mode for early branch validation, then moved the same experiment to `split` for
a manual canary, then handed off to an automated rollout for the final
promotion. The experiment gives you a net before the automation starts. And for
StatefulSets, where Argo Rollouts is not an option today, the experiment-pod
pattern is the net you have.

This decision is deliberate. An uncaught edge case that causes a segfault or
OOM in a pod, which is merged to main branch is harder to unwind than when this
happens in a separate branch with a dedicated standalone experiment deployment.

Hence, use both - experiments for manual canary testing, and Argo Rollouts for
automatic release rollout.

## Cleanup, which is the part that actually matters

Here is the thing about experiments: you accumulate them. A branch that was
interesting in March is noise in June. If cleanup is manual and fiddly, it does
not happen, and then you have a cluster full of half-forgotten Deployments and
nobody remembers which ones are safe to delete. This is the Kubernetes
equivalent of a garage where you keep putting boxes.

I solved this by leaning on Helm's declarative model, which does the right thing
if you let it. Helm renders the manifests, those manifests are the desired
state, and `helm upgrade` reconciles the cluster toward them. If a previous
render produced a Deployment and the current render does not, Helm deletes it.
So if a disabled or deleted experiment renders *nothing at all*, cleanup happens
on the next upgrade. No garbage collector, no TTL controller, no separate
script.

The rule that makes this work is simple, and it is also the rule I break most
often by accident: **every resource for an experiment has to be gated by the
same condition.** If the Deployment is wrapped in `if and $exp.enabled $matches`
but the canary Ingress is not, then disabling the experiment deletes the pods
and leaves the routing rule pointing at nothing. Users get 503s. You get a
support ticket. I have done this. Gate all three resources together—Deployment,
ConfigMap, Service, Ingress—and the cleanup is clean. The template above shows
the pattern.

There is one thing to remember: Helm only reconciles when it runs. Setting
`enabled: false` in Git does nothing until the pipeline runs `helm upgrade`. In
most teams this is fine because the pipeline runs on merge. But if your pipeline
has path filters and `experiments/` is not one of them, you will set `enabled:
false` and wonder why the experiment is still running. Check your path filters.
I speak from experience.

I also run `helm diff upgrade` in CI on any PR that touches `experiments/`. It
shows exactly what will be removed. A diff that shows a Deployment and an
Ingress going away, and nothing else, is what a clean disable looks like. If you
see other things disappearing, you have a gating problem.

If you install the experiment chart as a separate release, the cleanup happens
on that release's upgrade, which means your pipeline has to upgrade both. I
tried that for a while and went back to a single release because I kept
forgetting. There is no shame in choosing the setup you can actually remember to
operate.

## When I reach for this, and when I do not

I use this for:

- validating a risky branch before merge, usually with `traffic: none`
- reproducing a production-ish environment for a branch that behaves differently
  under load
- running two versions of a service side by side for comparison
- multiple developers working on different branches simultaneously, each with
  their own experiment
- a manual canary when I want a human watching the dashboards rather than a
  controller deciding
- StatefulSet experiments, where Argo Rollouts does not have a stable solution
  today

I do not use it as a replacement for Argo Rollouts when automated metric
analysis and automatic rollback are what the team needs. If the goal is "route
5% of traffic and roll back automatically on error-rate spikes," use Argo
Rollouts. This pattern is manual. You set `trafficPercent`, you watch the
graphs, you decide whether to raise it or set `enabled: false`. For some teams
that is a feature, because they want a person in the loop. For others it is a
limitation, because they want automation. Be honest about which team you are.

They do complement each other. I have used experiment pods in `none` mode for
early validation, then moved the same experiment to `split` for a manual canary,
then handed off to an automated rollout. The experiment gives you a net before
the automation starts. And for StatefulSets and for parallel branch experiments,
the experiment-pod pattern is doing work that Argo Rollouts does not currently
do.

## A note on StatefulSets

The same pattern works for StatefulSets, with one caveat. StatefulSets give pods
stable identities and persistent storage. Experiment pods will get ordinal names
like `experiment-myfeature-0` and `experiment-myfeature-1`. If you mount
persistent volumes, make sure the experiment uses its own volume claim templates
or a StorageClass that provisions per-pod volumes. Do not point an experiment at
the production PersistentVolumeClaim. That defeats the whole point, and you will
have a bad week.

Here is what that looks like for a StatefulSet. The production pods keep their
names, and the experiment StatefulSet gets its own ordinal pods:

```
$ kubectl get pods -l app.kubernetes.io/name=my-app -L experiment-name
NAME                     READY   STATUS    RESTARTS   AGE      EXPERIMENT-NAME
my-app-state-0           1/1     Running   0          9d
my-app-state-1           1/1     Running   0          9d
experiment-myfeature-0   1/1     Running   0          47m      myfeature
experiment-myfeature-1   1/1     Running   0          47m      myfeature
```

Cleanup is the same declarative reconcile, though PVCs created by a StatefulSet
may be retained depending on the reclaim policy, so look at that when you design
the volume templates. I have not lost data this way, but I have left PVCs behind
that took a while to find. They are very quiet about it.

The ConfigMap pattern applies to StatefulSets unchanged. The traffic dial
applies unchanged, though `split` mode with a StatefulSet experiment is a little
more delicate because stateful pods are not interchangeable; a request routed to
an experiment pod that has different state than its stable counterpart may
behave differently than a request routed to a stateless experiment pod. That is
worth thinking about before turning on `split` for a StatefulSet experiment.
`none` mode is almost always the right starting point for stateful workloads.

## From Helm templates to a controller

Everything above works with plain Helm, and it is still a good way to start. But
it has one weakness that better templates do not fix: nothing happens until
someone runs `helm upgrade`. An experiment that should have expired last month
keeps running. A disable that never reached the pipeline keeps running. A
cluster name with a typo quietly renders nothing. The chart describes the
desired state, but it cannot keep enforcing it.

That gap is what Kubernetes controllers are for, so I wrote one.
[Expo](https://github.com/saleyn/expo) adds an `Experiment` custom resource, and
its fields are the ones this article has been describing: a branch, a replica
count, a traffic mode, a per-experiment ConfigMap, and a cluster target. What
changes is how they are handled:

- **Traffic is a patch, not a commit.** Moving the dial is one command:
  `kubectl patch experiment feature-checkout-v2 -p '{"spec":{"trafficPercent":25}}'`.
  The controller reconciles the change without a pipeline run.
- **Expiry is built in.** A `ttl: "7d"` field disables the experiment when it
  runs out, so cleanup no longer depends on the pipeline or on someone
  remembering.
- **Problems show up in status.** Conditions such as `ConfigValid` and
  `TrafficRouted` appear in `kubectl describe`, so a bad cluster target or
  configuration is reported instead of silently producing nothing.
- **Git branches can drive it.** A webhook server handles branch events from
  GitHub, GitLab, and Gitea.

Nothing in Expo is tied to one application. It needs a branch, an image
convention, and a replica count, and it does not care what language the app is
written in. So I made it generic and published it as open source under the
Apache 2.0 license at [github.com/saleyn/expo](https://github.com/saleyn/expo).

Deploying it is three steps. Build and push the controller image, install the
CRD and the controller, then apply an experiment:

```bash
kubectl apply -f config/crd/bases/expo.aleynikov.org_experiments.yaml
make docker-build docker-push IMG=<some-registry>/expo:tag
make deploy IMG=<some-registry>/expo:tag
kubectl apply -f experiment.yaml
```

The RBAC manifests need cluster-admin privileges to install, which is the one
step I would not wave through on a shared cluster. Expo does not replace Argo
Rollouts, and it does not do metric analysis. What it does is keep the parallel,
human-watched experiments from turning into the garage full of boxes described
in the cleanup section, without relying on anyone to remember the cleanup.

## Dual-Mode Experiments: Synced and Dynamic

Expo's real strength emerges when you realize you do not have to choose between
the two models. The controller supports a **dual-mode design** that lets synced
and dynamic experiments coexist in the same cluster without conflict, and both
modes are driven by the same experiment spec file. Developers stay in control of
the spec; the difference is only how it gets deployed.

**Synced mode** keeps the Helm-and-Argo-CD approach intact. Teams write
experiment specs in a Git repository—the same `experiments/globals.yaml` and
spec files described earlier in this article. A GitOps tool like ArgoCD, Flux,
or Kargo renders the Helm chart from those specs, and plain Kubernetes resources
(Deployments, Services, Ingresses) land in the cluster. No Experiment CRs are
created. The GitOps tool owns the lifecycle entirely. These resources carry the
label `app.kubernetes.io/managed-by: gitops` and use the naming convention
`experiment-syn-{name}` to signal that GitOps is in control.

**Dynamic mode** uses the same experiment specs, but deploys them differently.
Instead of keeping them in Git and rendering them through Helm, teams apply
Experiment CRs directly to the cluster. The CR spec mirrors the fields from the
experiment config file—branch, replica count, traffic mode, ConfigMap, cluster
target. The Expo controller creates and manages the underlying resources, and
changes reconcile in seconds. The TTL field, the live traffic dial, and webhook
integration work here. These resources carry the label
`app.kubernetes.io/managed-by: expo` and use the naming convention
`experiment-dyn-{name}` to signal that Expo is in control.

The key design decision is that the two modes fork at the Helm template layer.
The chart does not create an Experiment CR in synced mode; it creates raw
Kubernetes resources. In dynamic mode, something outside the chart creates the
CR, and Expo handles it. This prevents the ownership conflicts that arise when
two entities try to manage the same resource. A GitOps tool will not interfere
with a resource created by Expo, and Expo will not touch a resource created by
GitOps. The developer writes the same spec file in both cases; the enforcement
model is what changes.

What this means in practice: for teams running a mix of long-lived,
rarely-changed experiments alongside short-lived, hand-dialed ones, you can keep
the Git-driven ones in Helm and ArgoCD (audit trail, slow dial, stable), and
spin up fast, auto-expiring dynamic ones for the manual canaries without leaving
either behind or sacrificing one model's benefits for the other's. The same
cluster, the same Expo installation, both modes live together with distinct
naming conventions and ownership labels making it clear who manages what.

## Expo versus Helm and Argo CD

Before coming up with the idea of the Expo project, I asked myself why anyone
would bother with a controller at all, when they could keep the specs in Git and
let Argo CD sync them. It is a fair question, and it deserves a careful answer,
because we've been running the Helm-and-Argo-CD version at work for a good while
before I wrote the controller, and I did not write it merely because I was
bored.

The honest framing is that these are not two implementations of the same thing
but using two different enforcement models, which gives Expo an opportunity to
be used in more agile environments, the area which Argo CD doesn't address.

Helm with Argo CD is a sync loop against Git. The desired state is whatever the
last commit rendered, and Argo CD reconciles the cluster toward it. That is a
genuinely good model, and for most of what a platform does it is the model I
want. But Git itself does not change. Nothing moves the desired state unless a
human commits.

Expo is a control loop. The controller watches the `Experiment` resources and
the pods they own, and it re-reconciles on its own schedule. It can change the
desired state without anyone touching Git. Almost every difference I am about to
describe falls out of that one sentence, so it is worth holding onto.

### What the controller does that Git cannot

The clearest case is expiry. An experiment with `ttl: "7d"` disables itself when
the clock runs out, because the controller re-queues itself and checks. Git has
no clock. To get the same behavior with Argo CD you need something outside Git
to edit Git on a schedule, or a second janitor controller, and now you are
maintaining the thing that was supposed to save you maintenance. The garage full
of boxes is solved structurally by Expo and only procedurally by GitOps, which
is to say it is solved by Expo and solved by a calendar reminder by GitOps. I
know which one of those I trust at 2am.

The traffic dial is the other one. Moving it with Expo is a single patch that
reconciles in seconds. In the Git model, nudging `trafficPercent` from 10 to 25
is a commit, a push, a review, and a sync cycle, and Argo CD polls on its own
interval by default. That round trip is fine for a release. It is the wrong
ergonomics for a human sitting in front of a dashboard trying to decide whether
the branch is safe, which is exactly the person this whole pattern is built for.

A few smaller things follow from the controller actually understanding what an
experiment is. The CRD validates fields at admission time, so a `traffic` value
that is not `none`, `split`, or `all`, or a `trafficPercent` outside 0 to 100,
gets rejected by `kubectl apply` instead of silently rendering nothing. The
silent-non-render failures I complained about earlier in the Helm section — the
cluster-name typo, the duplicate experiment name, the ungated Ingress — are
largely the class of bug a typed resource and a controller remove by
construction. And the status is real: `kubectl describe` shows conditions the
controller observed, pod readiness, and the traffic actually being served, not
Argo CD's "Synced and Healthy," which only ever means the cluster matches Git,
not that the experiment is doing anything useful.

### What Git and Argo CD do better

I want to be as fair here as I was with Argo Rollouts, because the controller is
not a free win.

Git gives you an audit trail, and that is not a small thing. Every state change
is a commit: who, when, why, diffable, and revertable. Expo's fast traffic dial
is a `kubectl patch`, which is an imperative mutation with no durable record of
who set the branch to 90 percent at 2 AM unless you are separately shipping your
API audit logs somewhere. The thing that makes Expo pleasant to operate is the
same thing that makes it harder to govern. For a regulated environment that
trade is often decided before the conversation starts.

The controller is also a new privileged component you now own. It wants
cluster-admin to install, it is a Deployment you have to monitor and upgrade,
and if it is down your TTLs do not fire and your patches do not reconcile. Helm
is a client-side tool with no cluster footprint at all, and Argo CD is one
shared platform component you very likely already run. Expo adds operational
surface area and a single point of failure for the one job it was brought in to
do.

Then there is maturity and generality. Helm and Argo CD are graduated,
battle-tested, and understood by everyone you will hire. Expo is a young project
with one maintainer and a v1 API, and betting a production-safety workflow on it
means owning that risk. And the Helm chart renders arbitrary Kubernetes objects,
so adding a NetworkPolicy or a ServiceMonitor or an HPA to an experiment is just
more YAML. Expo models the fields its CRD knows about, and anything outside that
schema you cannot express without changing the controller. GitOps is open-ended.
A CRD is a fixed contract. Both of those sentences are true at the same time,
and which one you read as the advantage depends on the day.

### The trap of running both

This is the one I would attach a warning label to, because it is easy to walk
into. If you let Argo CD manage your `Experiment` resources out of Git, and then
you reach for the fast `kubectl patch` to move the dial, you have created drift.
Argo CD will either flag the resource as out of sync or, if you have self-heal
turned on, quietly revert your change within its next cycle and undo the canary
adjustment you were in the middle of watching. The two models fight over who
owns the spec, and the fight is silent until it is confusing. Pick one owner per
field. Either experiments live in Git and you give up the fast dial, or they are
imperative and you give up the audit trail. You do not get both for free, and
pretending you do is how you end up debugging a traffic weight that keeps
resetting itself.

### How I actually choose

The controller earns its keep in exactly two places, and I try to be disciplined
about naming them: autonomous enforcement that depends on a clock or an event
rather than a commit — TTL, webhook-driven disable on merge, continuous status —
and the frictionless live dial for a human running a manual canary. If my
experiment workflow needs neither of those, if the experiments are long-lived,
the dial is touched rarely, and I value the paper trail, then Helm and Argo CD
are the lower-risk choice.

The more the workflow looks like "spin up a short-lived branch experiment,
babysit the dial for an hour, let it expire on its own," the more the controller
pays for itself. That is the manual-canary scenario this whole article is built
around, which is not a coincidence. It is why I wrote it.

## A few closing thoughts

The reasons I keep coming back to this pattern are not really about Kubernetes.
They are about the fact that production traffic finds things tests do not. A
second Deployment next to production, with a small replica count, its own
ConfigMap, and a traffic dial, gives you a way to find those things before every
pod is running the new code.

The implementation is boring on purpose. A globals file, a directory of specs, a
convention for image names, an optional cluster list, a traffic field, an
optional ConfigMap, and a gating condition that makes cleanup automatic. There
is nothing clever in here. That is the point. I have seen clever experiment
frameworks, and they are hard to debug at 2 AM when the experiment is the thing
that broke.

If you try this and something does not work, the first thing I would check is
the gating condition. Almost every problem I have had with this setup has been a
resource that was not inside the same `if` block as its Deployment. The second
thing I would check is cluster name typos. The third is whether your pipeline
actually ran `helm upgrade`. If you would rather not depend on that pipeline at
all, the controller version of this pattern is at
[github.com/saleyn/expo](https://github.com/saleyn/expo).

Good luck out there. May your traffic patterns be boring and your experiments be
dark.
