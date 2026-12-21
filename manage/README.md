Maximo Manage: Kyverno policy compliance
===============================================================================
The [Compliance Matrix](../README.md#compliance-matrix) shows one **Man** column for Manage. This page breaks it down by Manage version and component.

Compliance by version
-------------------------------------------------------------------------------
Status for the 18 core policies in [policies/](../policies/).

| Version | Foundation | Base | Health, Strategize, Collaborate | Other optional |
| ------- | :--------: | :--: | :-----------------------------: | :------------: |
| **9.1.7+** | ✅ | ❔ | n/a | n/a |
| 9.2.0 to 9.2.2 | ✅ | ❔ | ❔ | ❔ |
| **9.2.3+** | ✅ | ✅ | ✅ | ❔ |
| **9.3 Nov FC+** | ✅ | ✅ | ✅ | ✅ |

✅ Compliant | ❔ No compliance claim | n/a Not in scope for that stream

- `ibm-require-ro-rootfs` is only satisfied when `spec.settings.readOnlyRootFilesystem` is enabled, see [Read-only root filesystem](#read-only-root-filesystem).
- Other optional components: `acm`, `aviation`, `civil`, `envizi`, `hse`, `icd`, `nuclear`, `oilandgas`, `oracleadapter`, `sapadapter`, `serviceprovider`, `spatial`, `transportation`, `tririga`, `utilities`, `workday`, `aip`.
- "Nov FC" is the November 9.3 release. Replace it with the exact version number once confirmed.

Version notes
-------------------------------------------------------------------------------
### 9.1.x
From **9.1.7**, 9.1.x supports **foundation-only** mode. Foundation is compliant. `base` has no compliance claim, and optional components are not in scope. To get `base` compliance, move to 9.2.3 or later.

### 9.2.x
- **9.2.0 to 9.2.2:** foundation only. Foundation is compliant, and the other components have no compliance claim.
- **9.2.3+:** `base`, `health`, `strategize` and `collaborate` are also compliant.
- Do not use `enforce` mode with `base` before 9.2.3.

### 9.3.x
From **9.3 Nov FC**, foundation, `base` and all optional components are compliant.

Read-only root filesystem
-------------------------------------------------------------------------------
- **Opt-in.** `spec.settings.readOnlyRootFilesystem` defaults to `false`. The MAS CLI does not enable it. An administrator enables it after install.
- **Default volumes.** When enabled, the operator mounts default ephemeral volumes over the paths that must stay writable, for example `/tmp`, `/logs`, `/managefiles`, and the Liberty directories under `/opt/ibm/wlp`.
- **Overriding.** Add or replace volumes in the `ManageWorkspace` CR with `spec.settings.deployment.ephemeralVolumes`. Use `spec.settings.deployment.persistentVolumes` for data that must survive a restart. Give each custom volume a `storageClassName` and each custom `emptyDir` a `sizeLimit`.
- **Extra write paths.** Any folder a customization or Maximo system property writes to needs a volume with a matching `mountPath`. Without it, pods can fail to start or hit write errors.
- **Storage.** If the cluster cannot provide the volume storage, pods restart.

### Default ephemeral volume mappings

When `readOnlyRootFilesystem` is enabled, the operator adds the volumes below to each pod type.

- **Type.** Every default volume is a generic ephemeral volume (`ephemeral.volumeClaimTemplate`) with access mode `ReadWriteOnce`. The size is the storage request.
- **Storage class.** The claim uses `deployment.ephemeralStorageClassName` when it is set. Otherwise it uses the cluster default `StorageClass`.
- **Skipped defaults.** A default volume is not created when a `persistentVolumes` entry, or an `ephemeralVolumes` entry, already uses the same `mountPath`. Your volume replaces the default.

#### maxinst pod :

| Volume name | Mount path | Default size |
| ----------- | ---------- | ------------ |
| `var-log` | `/var/log` | 10Mi |
| `opt-ansible-tmp` | `/opt/ansible/.ansible/tmp` | 10Mi |
| `tmp` | `/tmp` | 200Mi |
| `fips-temp` | `/fips-temp` | 10Mi |
| `wlp-usr-servers-default` | `/opt/was/liberty/wlp/usr/servers/default` | 200Mi |
| `wlp-usr-shared` | `/opt/was/liberty/wlp/usr/shared` | 50Mi |
| `managefiles` | `/managefiles` | 50Mi |

The last volumes depend on the deployment:

| Deployment | Volume name | Mount path | Default size |
| ---------- | ----------- | ---------- | ------------ |
| Foundation only | `smp-maximo` | `/opt/IBM/SMP/maximo` | 5Gi |
| With `base` or optional components | `maximo-tools` | `/opt/IBM/SMP/maximo/tools/maximo` | 3Gi |
| With `base` or optional components | `maximo-applications` | `/opt/IBM/SMP/maximo/applications` | 3Gi |

#### Server bundle pods :

Each volume is mounted in the containers listed under **Container**.

| Volume name | Mount path | Container | Default size |
| ----------- | ---------- | --------- | ------------ |
| `var-log` | `/var/log` | bundle, monitor agent | 10Mi |
| `opt-ansible-tmp` | `/opt/ansible/.ansible/tmp` | bundle, monitor agent | 10Mi |
| `tmp` | `/tmp` | bundle, monitor agent | 500Mi |
| `managefiles` | `/managefiles` | bundle, monitor agent | 50Mi |
| `wlp-usr` | `/opt/ibm/wlp/usr` | bundle | 2Gi |
| `logs` | `/logs` | bundle | 5Gi |
| `wlp-output-dfserver` | `/opt/ibm/wlp/output/defaultServer` | bundle | 2Gi |
| `airoot` | `/airoot` | bundle | 500Mi |
| `dmroot` | `/dmroot` | bundle | 500Mi |
| `config` | `/config` | monitor agent | 10Mi |
| `wlp-usr-servers-default` | `/opt/was/liberty/wlp/usr/servers/default` | monitor agent | 200Mi |
| `wlp-usr-shared` | `/opt/was/liberty/wlp/usr/shared` | monitor agent | 50Mi |

#### JMS server pod

| Volume name | Mount path | Default size |
| ----------- | ---------- | ------------ |
| `var-log` | `/var/log` | 10Mi |
| `opt-ansible-tmp` | `/opt/ansible/.ansible/tmp` | 10Mi |
| `tmp` | `/tmp` | 100Mi |
| `wlp-usr` | `/opt/ibm/wlp/usr` | 2Gi |
| `managefiles` | `/managefiles` | 50Mi |
| `logs` | `/logs` | 5Gi |
| `wlp-output-dfserver` | `/opt/ibm/wlp/output/defaultServer` | 2Gi |
| `jms-log` | `/jms-log` | 500Mi |
| `jmsstore-log` | `/jmsstore` | 500Mi |

Source: `default-ephemeral-volumes.yml.j2` in the `manage-deployment` role (admin pod) and the `manageserverbundle` role (bundle and JMS pods).

### Customizing ephemeral volume mappings

Define custom ephemeral volumes in the `ManageWorkspace` CR under `spec.settings.deployment.ephemeralVolumes`. Each entry needs an `ephemeralVolumeName` and a `mountPath`, plus a volume source such as `ephemeral.volumeClaimTemplate`.

- **Replace a default.** Use the same `mountPath` as the default volume. The operator then skips the default for that path and mounts your volume instead. This changes the size, storage class, or type of a default volume.
- **Add a volume.** Use a `mountPath` that is not in the [default mappings](#default-ephemeral-volume-mappings), for example for a folder a customization writes to.
- **Scope.** An entry is mounted in the server bundle pods and the JMS server pod. Set `mountToMaxintOnly: true` to mount it in the `maxinst` pod only. In that case the bundle pods keep their defaults, so a maxinst pod default can only be replaced this way.

Example: replace the default `/tmp` volume (500Mi on bundle pods) with a 1Gi volume on a named storage class.

```yaml
spec:
  settings:
    deployment:
      ephemeralVolumes:
        - ephemeralVolumeName: tmp
          mountPath: /tmp
          ephemeral:
            volumeClaimTemplate:
              spec:
                accessModes:
                  - ReadWriteOnce
                storageClassName: nfs-storage-1
                resources:
                  requests:
                    storage: 1Gi
```

Apply the change with `oc apply -f <file>.yaml`, or edit the CR with `oc edit manageworkspace <instance>-<workspace> -n mas-<instance>-manage`. The operator rolls the affected pods.

### Storage class configuration

The default ephemeral volumes get their storage class from one setting in the `ManageWorkspace` CR: `spec.settings.deployment.ephemeralStorageClassName`.

- **Default.** The value is an empty string. The operator then leaves `storageClassName` out of every default volume claim, and the cluster default `StorageClass` is used.
- **Override.** Set `ephemeralStorageClassName` to the name of a `StorageClass` that exists on the cluster. The operator adds it as `storageClassName` to every default ephemeral volume of the `maxinst`, server bundle and JMS server pods. The same value is passed to the other Manage components that use ephemeral volumes.
- **Cluster default `StorageClass`.** When the setting is empty and the cluster has a default `StorageClass`, Kubernetes fills in `storageClassName` on each generated `PersistentVolumeClaim` when it is created.
- **No default `StorageClass`.** Set `ephemeralStorageClassName`. Without a cluster default, the generated claims have no `storageClassName`, they stay `Pending`, and `ibm-require-storageclass` reports them.
- **Custom volumes.** `ephemeralStorageClassName` does not apply to entries you add under `ephemeralVolumes`. Set `storageClassName` in each entry's `volumeClaimTemplate.spec`, as in [Customizing ephemeral volume mappings](#customizing-ephemeral-volume-mappings).

Example: use the `nfs-storage-1` storage class for all default ephemeral volumes.

```yaml
spec:
  settings:
    deployment:
      ephemeralStorageClassName: nfs-storage-1
```

Limitations
-------------------------------------------------------------------------------
The compliance statements cover the IBM-delivered product only.

- **Custom archive customizations:** the customer is responsible for making them compliant. Before enabling `readOnlyRootFilesystem`, list every path a customization writes to and add a volume for each. Two system properties to check:
  - `mxe.optimization.tempfolder` (scheduler). A custom value needs its own volume.
  - `maximo.mobile.db.gen.dir`. It must be set for preloaded mobile databases, otherwise the location is not writable.
- **Accelerators:** out of scope, whether from IBM or a partner. IBM does not assess them, and the vendor is responsible for their compliance. This applies to every version.
- **Build pods:** pods labelled `openshift.io/build.name` are exempt from several policies, because OpenShift builds do not support them. Exempt is not compliant. `ibm-require-ro-rootfs` has no such exemption. The exclusions are defined in each policy under [policies/](../policies/).

Additional (Ford) policies
-------------------------------------------------------------------------------
The five policies in [additional-policies/ford/](../additional-policies/ford/) are not met by default. Manage is configurable so that a customer can meet them: set `replicas: 2` in the `podTemplates` and add `PodDisruptionBudget` resources. See the [fixtures](../additional-policies/ford/test/).

Checking your cluster
-------------------------------------------------------------------------------
```bash
oc label namespace mas-<instance>-manage ibm.com/kyverno=audit
pytest -q -r A test_policies.py --namespace mas-<instance>-manage
```

Start in `audit` mode. Under `enforce`, a non-compliant resource fails the install. See [Validating Policies](../README.md#validating-policies).
